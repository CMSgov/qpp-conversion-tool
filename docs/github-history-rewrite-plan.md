# GitHub History Rewrite Implementation Plan

> **For agentic workers:** REQUIRED SUB-SKILL: Use superpowers:subagent-driven-development or superpowers:executing-plans to implement this plan task-by-task. Steps use checkbox (`- [ ]`) syntax for tracking.

**Goal:** Remove the leaked Terraform plan blob (`9c1bb260e9e2e67f6ec21c37909c3914d46db3eb`) from GitHub-accessible history of `CMSgov/qpp-conversion-tool`, leave only clean `develop` and `master` branch histories, and clean up forks, pull-request refs, tags, caches, and clones without breaking production releases.

**Architecture:** Start by deleting every GitHub branch except `develop` and `master` to eliminate stale branch heads that could reintroduce the blob. Then freeze both long-lived branches, perform one combined `git-filter-repo` rewrite in a fresh clone so both branches receive consistent new commit SHAs, validate locally, force-push both branches and rewritten tags, and coordinate GitHub Support/fork/clone/cache cleanup. Credential rotation remains mandatory and separate: history cleanup does not make a leaked secret safe.

**Tech Stack:** Git, `git-filter-repo` >= 2.47, GitHub CLI/API, GitHub branch protection/rulesets, GitHub Support, CodeBuild/CI artifact stores.

**Spec:** Incident findings for blob `9c1bb260e9e2e67f6ec21c37909c3914d46db3eb` (`infrastructure/terraform/prod/plan.out`, introduced in `80df1c26368c7ca348b46fa7632cd01a479e393a`, removed in `ba93e9f32eaa08330dcec9348919264189221433`). Both `develop` and `master` currently contain the leaked commit and can reach the blob.

---

## Global Constraints

- **Task 1 is the first execution step:** delete every GitHub branch except `develop` and `master` before any rewrite work begins.
- **Never include secret values in commands, logs, tickets, commits, or incident notes.** Refer to variables by name and blob/commit SHAs only.
- **Do not delete tags, releases, `develop`, or `master` during Task 1.** Tags and rewritten history are handled after the branch cleanup.
- **Rewrite `develop` and `master` together in one `git-filter-repo` run** from the same fresh clone. Do not use `--refs` to limit the rewrite to `develop`.
- **Do not merge cleaned `develop` into `master` or reset `master` to cleaned `develop`.** Both approaches either retain the old blob in `master` history or discard master-only release commits.
- **Rotate/revoke all exposed credentials before force-pushing rewritten history.** Confirm the rotation tickets are complete or that the incident commander has explicitly accepted the residual risk.
- **Freeze pushes, merges, and production releases during rewrite and force-push.** Restore branch protections immediately after force-push.
- **Preserve evidence in a restricted location.** Do not create backup branches in the repository; backups containing the blob must stay in access-controlled incident storage.
- **Assume old commits remain reachable by SHA and in forks/clones until explicitly purged.** Rotation is the primary security control.

## Review Focus

- Cleaning only `develop` leaves `master` with the blob and causes mismatched SHAs between the two branches.
- A force-push succeeds for one branch but fails for the other, leaving inconsistent history; verify both remote refs after pushing.
- Old clones, forks, unrewritten branches, tags, or CI caches reintroduce or retain the blob after the rewrite.
- GitHub PR refs (`refs/pull/*`) and cached commit views remain accessible by SHA even after force-push; GitHub Support handles only eligible sensitive-data removals.
- Production deployment or release automation keyed to `master` commit SHAs, tags, or branch protection breaks or deploys from old history.

---

### Task 1: Branch cleanup — delete all GitHub branches except `develop` and `master`

**Files:**
- Modify: GitHub remote branch refs in `CMSgov/qpp-conversion-tool` (no local source files changed)

**Interfaces:**
- Consumes: repository admin access and incident authorization to delete remote branches.
- Produces: GitHub repository with exactly two remote branch heads, `develop` and `master`; recorded inventory of deleted branches and affected pull requests for later cleanup.

- [ ] **Step 1: Announce the branch freeze and capture the branch inventory**

Run from a fresh or up-to-date clone:

```bash
git fetch --prune origin
git ls-remote --heads origin | tee ct-branch-inventory-before.txt
```

Record in the restricted incident record:
- every branch name and SHA,
- which branches contain `80df1c26368c7ca348b46fa7632cd01a479e393a`,
- the current SHAs of `develop` and `master` (these must remain untouched in this task),
- all open pull requests and their head/base branches.

Do not create backup branches in the repository. If branch backups are required, export them to restricted encrypted incident storage.

- [ ] **Step 2: Record and close or accept closure of open PRs targeting branches to be deleted**

List open PRs with `gh pr list --state open --limit 1000 --json number,headRefName,baseRefName,url`. Record their numbers and head SHAs for later GitHub Support/PR-ref cleanup. Close PRs against branches that will be deleted, or note that deleting the branch may close them automatically. Do not delete `develop` or `master`; PRs targeting them will be handled during the rewrite freeze in Task 2.

- [ ] **Step 3: Temporarily remove only the protections blocking deletion of non-long-lived branches**

Use GitHub branch protection/ruleset settings to disable deletion blocks on branches other than `develop` and `master`, or perform the deletions with an owner/admin override. Do not modify `develop` or `master` protections in this task. Record any protection changes made.

- [ ] **Step 4: Delete every remote branch except `develop` and `master`**

Generate the exact list and delete each branch:

```bash
git ls-remote --heads origin \
  | awk '{print $2}' \
  | sed 's#^refs/heads/##' \
  | grep -vxE 'develop|master' \
  | tee ct-branches-to-delete.txt

while IFS= read -r branch; do
  echo "Deleting origin/${branch}"
  git push origin --delete "${branch}" || echo "FAILED: ${branch}"
done < ct-branches-to-delete.txt
```

Re-run failed deletions after resolving protection or permission issues. Do not substitute a wildcard that could match `develop` or `master`.

- [ ] **Step 5: Verify only `develop` and `master` remain and were unchanged**

```bash
git ls-remote --heads origin | tee ct-branch-inventory-after.txt
git fetch --prune origin
```

Expected: `ct-branch-inventory-after.txt` contains exactly `refs/heads/develop` and `refs/heads/master`, with the same SHAs recorded in Step 1. Any remaining extra branch must be deleted before proceeding.

- [ ] **Step 6: Report cleanup completion and remaining exposure**

Report the deleted branch list, any failed deletions, and the list of PR refs/forks/tags still requiring later cleanup. Note explicitly that branch cleanup does not remove the blob from Git history, tags, PR refs, forks, or existing clones.

---

### Task 2: Pre-rewrite freeze and evidence preservation

**Files:**
- Modify: GitHub branch protections, deployment/release freeze state, incident evidence record
- Create: restricted pre-rewrite evidence snapshot outside the repository

**Interfaces:**
- Consumes: Task 1's two-branch repository state.
- Produces: frozen `develop`/`master`, recorded refs/tags/PR/forks metadata, confirmation that credentials were rotated/revoked, and evidence for GitHub Support.

- [ ] **Step 1: Confirm credential rotation status**

Obtain written confirmation from the incident commander that DB, Splunk, FMS, TLS/SSL, and any other leaked credentials have been rotated/revoked, or that residual risk is explicitly accepted. Do not force-push rewritten history while exposed credentials remain valid.

- [ ] **Step 2: Freeze `develop`, `master`, and production releases**

Notify developers and release/deployment owners that pushes, merges, and releases are frozen. Confirm the production deployment pipeline will not auto-deploy during the force-push window. Merge or close all open PRs targeting `develop` or `master` and record their numbers before rewriting.

- [ ] **Step 3: Capture all refs and GitHub metadata needed for cleanup**

In a restricted workspace, record:

```bash
git ls-remote origin > ct-pre-rewrite-refs.txt
gh api --paginate repos/CMSgov/qpp-conversion-tool/forks --jq '.[].full_name' > ct-forks.txt
gh pr list --state all --limit 1000 --json number,headRefName,baseRefName,state,url > ct-prs.json
gh release list --limit 1000 > ct-releases.txt
```

Also record repository visibility, default branch (`develop`), branch protection/ruleset settings for `develop` and `master`, and tag names/SHAs. Store sensitive inventories outside the repo with restricted access.

- [ ] **Step 4: Preserve evidence securely**

Keep the existing encrypted forensic copy of the leaked blob/`plan.out` with access restricted to incident responders. Confirm its SHA-256/hash matches the incident record. Do not place evidence in a repository branch, PR, issue, or shared chat.

---

### Task 3: Perform one combined `git-filter-repo` rewrite for `develop` and `master`

**Files:**
- Modify: fresh local clone history (no repository files committed)
- Create: restricted working clone and `git-filter-repo` output record

**Interfaces:**
- Consumes: frozen repo with only `develop` and `master` branch heads; `git-filter-repo` >= 2.47.
- Produces: rewritten fresh clone with both `develop` and `master` sharing consistent new SHAs, blob removed, and recorded first changed commits/PR count/LFS details.

- [ ] **Step 1: Install/verify `git-filter-repo` >= 2.47**

```bash
git-filter-repo --version
```

Expected: version `2.47` or newer. If older, install a current release (for example `brew install git-filter-repo`).

- [ ] **Step 2: Create a fresh clone from GitHub**

```bash
git clone https://github.com/CMSgov/qpp-conversion-tool.git ct-rewrite
cd ct-rewrite
git checkout develop
git branch master origin/master
git branch --list -a
git show-ref
```

Ensure the clone contains local `develop` and `master` branches and all tags. If `origin/develop` or `origin/master` is missing, stop and fix the clone before proceeding. Do not reuse the incident workspace clone or a developer clone that contains stale refs/objects.

- [ ] **Step 3: Verify the leaked blob is reachable from both branches before rewriting**

```bash
git rev-list --objects origin/develop | grep '^9c1bb260e9e2e67f6ec21c37909c3914d46db3eb' || true
git rev-list --objects origin/master | grep '^9c1bb260e9e2e67f6ec21c37909c3914d46db3eb' || true
```

Expected: blob is found for both branches, confirming both need rewriting. Also verify no other secret-bearing paths were identified during the incident scan; if additional paths/patterns are approved for removal, include them in the same rewrite.

- [ ] **Step 4: Rewrite `develop`, `master`, and tags together**

Run without `--refs` so all refs in the fresh clone are rewritten consistently:

```bash
set -o pipefail
git-filter-repo \
  --sensitive-data-removal \
  --invert-paths \
  --path infrastructure/terraform/prod/plan.out \
  | tee ../ct-filter-repo-output.txt
```

If the incident scan identified other secret-bearing paths, add one `--path <path>` argument per path in this same run. If secret strings were copied into other files and a replacement is required, coordinate an approved `--replace-text` file and run it in the same rewrite; never put literal secret values in shell history.

Record from `ct-filter-repo-output.txt`:
- `NOTE: First Changed Commit(s)`
- `NOTE: There were LFS Objects Orphaned by this rewrite` (if present)
- PR ref count from `.git/filter-repo/changed-refs`:

```bash
grep -c '^refs/pull/.*/head$' .git/filter-repo/changed-refs
```

- [ ] **Step 5: Confirm both long-lived branches were rewritten consistently**

```bash
git for-each-ref --format='%(refname) %(objectname)' refs/heads refs/tags
git log --oneline --decorate -10 master
git log --oneline --decorate -10 develop
```

Expected:
- local `master` and `develop` exist and contain rewritten history,
- `master`-only release commits (for example `Prepare release v2026.12.30.01` equivalents) are preserved under new SHAs,
- `develop` backfill/merge commits are preserved under new SHAs,
- no branch was left on the old history.

---

### Task 4: Validate rewritten history locally before pushing

**Files:**
- Modify: none (validation only)

**Interfaces:**
- Consumes: rewritten clone from Task 3.
- Produces: evidence that the blob is unreachable from both branches and tags and that expected branch content/commit graph is intact.

- [ ] **Step 1: Verify the blob is absent from all refs**

```bash
git rev-list --objects --all | grep '^9c1bb260e9e2e67f6ec21c37909c3914d46db3eb' && echo "FAIL: blob still reachable" || echo "PASS: blob unreachable"
git log --all --oneline -- infrastructure/terraform/prod/plan.out
```

Expected: `PASS: blob unreachable`; the path log produces no commits. If the blob is still reachable, stop and investigate additional paths/refs before pushing.

- [ ] **Step 2: Verify both branches and tags are on rewritten history and commit counts are preserved**

Compare pre-rewrite commit counts (from incident record) with `git rev-list --count develop` and `git rev-list --count master`. Confirm expected downstream release work and development merges remain present. Confirm no old refs remain in `.git/refs` or via `git show-ref` (other than expected rewritten branches/tags).

- [ ] **Step 3: Run a secret scan against the rewritten history**

Use the updated Gitleaks configuration or an isolated scan in the restricted workspace. Scan full rewritten history for `plan.out`, Terraform state/plan patterns, and the credential variable names involved in the incident. Keep reports redacted and outside shared logs. Expected: no findings for the removed blob/secret values.

- [ ] **Step 4: Smoke-build the rewritten branches**

Check out each branch and run the normal build/smoke check required by the repo (for example `mvn clean compile` or the project's standard CI command) in the restricted workspace. Expected: both `develop` and `master` build equivalently to pre-rewrite state. Do not commit build artifacts.

---

### Task 5: Force-push rewritten `develop`, `master`, and tags

**Files:**
- Modify: GitHub remote refs for `develop`, `master`, and tags; branch protection/ruleset settings temporarily

**Interfaces:**
- Consumes: validated rewritten clone from Task 4; Task 2 freeze and protection records.
- Produces: GitHub `develop` and `master` updated to new SHAs, rewritten tags pushed, original protections restored, and local/remote SHAs matching.

- [ ] **Step 1: Reconfirm freeze and temporarily allow force-push on both branches**

Ensure production deployments, merges, and pushes remain frozen. Temporarily disable force-push blocks/branch protections on `develop` and `master` (or use an approved admin bypass) and record exact original settings. Keep other protections in place where possible.

- [ ] **Step 2: Force-push both long-lived branches together**

From the rewritten clone:

```bash
git push --force origin develop master
```

Expected: both refs update successfully. If either fails, resolve the protection/permission issue and re-run both together; do not leave one branch on old history.

- [ ] **Step 3: Force-push rewritten tags**

```bash
git push --force origin --tags
```

Verify tags containing old history were updated and no remote tag still points to the old history. Do not restore/delete the old blob through a tag ref. If a tag cannot be updated due to protection, record it and delete/recreate it under approved release ownership.

- [ ] **Step 4: Restore branch protections and verify remote state**

Restore exact original protection/ruleset settings for `develop` and `master`. Verify:

```bash
git ls-remote --heads origin
git ls-remote --tags origin
git rev-parse origin/develop origin/master
```

Expected:
- only `refs/heads/develop` and `refs/heads/master` exist,
- `origin/develop` and `origin/master` match the rewritten local SHAs,
- protections are restored and force-pushes are blocked again.

- [ ] **Step 5: Verify deployment pipeline state**

Keep production release freeze until the deployment pipeline is validated against the new `master` SHA. Confirm no pipeline, webhook, or release job is pinned to old commit SHAs; if pinned, update to the new SHAs before unfreezing releases.

---

### Task 6: GitHub Support, PR refs, releases, forks, and artifact cleanup

**Files:**
- Modify: GitHub Support ticket, GitHub releases/PR comments/wiki/issues, fork repositories, CI artifact stores

**Interfaces:**
- Consumes: Task 3 recorded first changed commits/PR count/LFS output; Task 2 fork/PR/release inventories.
- Produces: GitHub cached refs/PR diffs requested for purge, forks handled, stale releases/PR content cleaned, and artifact stores purged of the blob.

- [ ] **Step 1: Open a GitHub Support sensitive-data removal request**

Use the GitHub Support portal. Include:
- repository: `CMSgov/qpp-conversion-tool`,
- number of affected PR refs from Task 3,
- **First Changed Commit(s)** from `git-filter-repo` output,
- any orphaned LFS objects reported (upload named file if requested),
- general data type and reason, **without including secret values**.

Request removal/purge of internal PR references and cached views for the old blob/commits. Acknowledge that Support only assists with eligible sensitive-data requests and may decline if risk is considered mitigated by rotation.

- [ ] **Step 2: Clean pull request/issue/release text containing copied secrets**

Search PR bodies, comments, issue bodies/comments, release notes, wiki pages, and commit messages for quoted secret values or direct links to the leaked file. Redact/remove them under incident evidence procedures; preserve copies in restricted incident storage. Do not rely on Support to clean prose text.

- [ ] **Step 3: Clean tags, releases, and release automation**

Ensure old tags no longer point to old commits; update or recreate releases to reference rewritten tags/commits. Check whether old release assets or generated source archives still include `plan.out` or secrets; delete/replace such assets. Coordinate with release owners before changing production release records.

- [ ] **Step 4: Handle forks**

Use the fork inventory from Task 2:
- For organization-owned forks, delete or rewrite them as appropriate.
- For external forks, notify owners with instructions to delete the fork or purge the blob/history. GitHub cannot provide owner contact information and cannot remove data from forks automatically.
- Record forks that remain uncooperating as residual risk in the incident record.

- [ ] **Step 5: Purge caches and artifact stores**

Search and purge copies of the blob from:
- GitHub Actions artifacts/caches/logs,
- CodeBuild caches and S3 artifact buckets,
- Nexus repositories/artifact storage,
- SonarQube/coverage/report storage,
- Docker layers and any other build/artifact storage.

Confirm no CI job downloads or publishes `plan.out` going forward. Do not upload secret-bearing evidence or unredacted scan reports to shared artifact stores.

---

### Task 7: Clean developer clones and local environments

**Files:**
- Modify: developer local clones/refs (coordination step; no repo source changes)

**Interfaces:**
- Consumes: rewritten remote `develop`/`master` from Task 5; cleanup notice to developers.
- Produces: developers working from clean clones with no old blob objects and no old branches capable of reintroducing history.

- [ ] **Step 1: Notify all developers and release owners**

Send instructions explaining that history was rewritten, `develop` and `master` SHAs changed, and old clones/branches must not be pushed or merged. Emphasize: **rebase old work onto the rewritten branches; never merge old history back in.**

- [ ] **Step 2: Require developers to re-clone or fully clean clones**

Preferred: delete the old clone and re-clone `develop` (and `master` as needed) from GitHub. If cleanup is necessary, delete old local/remote-tracking branches, expire reflogs, and run `git gc --prune=now --aggressive`. Verify the old blob is gone:

```bash
git rev-list --objects --all | grep '^9c1bb260e9e2e67f6ec21c37909c3914d46db3eb' && echo "OLD BLOB PRESENT" || echo "CLEAN"
```

Expected: `CLEAN`. Confirm no developer has an old branch that could be pushed back to GitHub.

- [ ] **Step 3: Verify GitHub old clone/repo state from a fresh clone**

From a brand-new clone, repeat the blob check for all refs, confirm only `develop` and `master` remote heads exist, and confirm branch protection is restored. Record the result in the incident record.

---

### Task 8: Final verification, deployment recovery, and incident closeout

**Files:**
- Modify: incident record, release/deployment state, monitoring configuration

**Interfaces:**
- Consumes: all previous tasks; credential rotation confirmations; GitHub Support response.
- Produces: validated clean GitHub history, resumed production releases, monitoring window, and documented residual risk.

- [ ] **Step 1: Verify old GitHub URLs/cached views and Support outcome**

Check whether old blob/commit URLs remain accessible by SHA after Support's response/cache purge. Record outcome:
- removed/purged,
- still cached by GitHub (document as residual risk until natural GC/Support follow-up),
- forks/clones outside CMS control.

Do not re-add/re-push old refs to work around caching.

- [ ] **Step 2: Resume production deployment using new `master` SHA**

Unfreeze releases only after a normal build/deploy from rewritten `master` succeeds. Verify the deployed application health, logging flow, and configuration (the rotated secrets must be loaded from the approved secret store, not from repo artifacts). Record the new deployed commit SHA.

- [ ] **Step 3: Run final secret scans and monitoring**

Run the updated Gitleaks/full-history scan and GitHub secret scanning checks on both long-lived branches. Increase monitoring for the incident window: old blob/commit access attempts, unexpected branch/release creation, old clone pushes, anomalous GitHub/Splunk/API activity, and deployment failures.

- [ ] **Step 4: Close out and link follow-up tickets**

Link this plan to:
- credential rotation/revocation tickets (DB, Splunk, FMS, TLS/SSL, KMS review, host/network containment),
- Gitleaks hardening ticket (full-history scan, current rules, blocking CI, pre-commit, push protection),
- `.gitignore`/`.env` template hygiene ticket,
- GitHub Support ticket and fork cleanup records.

Document root cause, timeline, deleted branches, rewritten SHAs, residual risks (external forks, cached views, developer clones), and lessons learned. Obtain incident commander/CISO/privacy sign-off before closing the incident.
