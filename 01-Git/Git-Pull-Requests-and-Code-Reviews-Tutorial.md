# Git Pull Requests and Code Reviews

**Technical Interview Preparation | Tutorial 02**  
**Level:** Beginner to Advanced  
**Audience:** SQL Server, SSIS, ETL, Data Warehousing and BI professionals

## Learning outcomes

After this tutorial, you can explain pull requests (PRs), create and review them in GitHub, respond to feedback, understand approvals and branch protection, and answer common interview questions.

## 1. What is a pull request?

A **pull request** proposes merging changes from a **head/compare branch** into a **base branch**. It provides a place to inspect differences, discuss implementation, request reviews and run automated checks before integration.

For example, a developer improves a SQL stored procedure on `feature/optimize-customer-load` and opens a PR targeting `main`. The PR does **not** automatically deploy SQL to a database. Deployment is a separate action, typically managed by a release process or CI/CD pipeline.

```text
main:                         A---B---C
                                       \
feature/optimize-customer-load:         D---E
                                         |
                                         +--> Pull request into main
```

**Interview answer:** A pull request is a collaboration and review mechanism used to propose and validate changes before merging them into a target branch.

## 2. Why do teams use pull requests?

- Review code for correctness, maintainability and security.
- Share context about why changes were made.
- Run tests and automated checks before merging.
- Catch SQL performance or ETL data-quality issues early.
- Keep a traceable record of discussion, approvals and changes.

**Pull request vs commit vs merge**

| Term | Meaning |
|---|---|
| Commit | Snapshot of staged changes in Git history |
| Push | Send local commits to a remote repository |
| Pull request | Propose, discuss and validate integration of changes |
| Merge | Integrate changes into the target branch |

## 3. Practical example: SQL Server ETL change

**Scenario:** A customer-loading stored procedure needs a performance improvement. Work in your own practice repository, not with confidential production code.

### Step 1: Start from current `main`

In Git Bash, inside your local clone:

```bash
git switch main
git pull --ff-only origin main
```

### Step 2: Create a feature branch

```bash
git switch -c feature/optimize-customer-load
```

### Step 3: Add a sample SQL script

Create `SQL-Server/usp_LoadCustomer_Example.sql`:

```sql
-- Educational example only; not a complete ETL loader.
CREATE OR ALTER PROCEDURE dbo.usp_LoadCustomer_Example
    @ModifiedSince datetime2(0)
AS
BEGIN
    SET NOCOUNT ON;

    SELECT CustomerID, CustomerName, ModifiedDate
    FROM dbo.Customer
    WHERE ModifiedDate >= @ModifiedSince;
END;
```

**Why this is a better teaching pattern:** The caller provides the watermark rather than the procedure assuming the last 24 hours. A production incremental load still needs a persisted successful watermark, boundary handling, idempotency, and delete detection where applicable.

### Step 4: Review, stage and commit

```bash
git status
git diff
git add SQL-Server/usp_LoadCustomer_Example.sql
git commit -m "Add parameterized customer load example"
```

For a new untracked file, `git diff` alone will not show its contents until it is staged; use `git diff --cached` after `git add` to inspect the staged version.

### Step 5: Push the feature branch

```bash
git push -u origin feature/optimize-customer-load
```

### Step 6: Create the PR in GitHub

1. Open your GitHub repository.
2. Choose **Pull requests** > **New pull request** (or use the **Compare & pull request** prompt).
3. Set **base** to `main` and **compare** to `feature/optimize-customer-load`.
4. Review **Files changed** to confirm only intended files are included.
5. Enter a meaningful title and description.
6. Choose **Create pull request**. You can use **Create draft pull request** if the work is not ready for review.
7. Request a reviewer if your repository and permissions support it.

### Sample PR title and description

**Title:** Parameterize customer ETL extraction watermark

```markdown
## Summary
- Add a sample stored procedure with a ModifiedSince parameter.
- Keep changes isolated to the SQL example.

## Why
- Demonstrate a repeatable approach to filtering changed records.

## Validation
- Reviewed syntax and intended query logic.
- Production deployment: not performed.

## Risks / Follow-up
- Requires source table and suitable indexing in a real environment.
- Production ETL requires persisted watermark and retry logic.
```

## 4. How code reviews work

Reviewers typically inspect the **Files changed** tab and can:

- Add a general comment.
- Add a line-level or multi-line comment.
- **Comment** without approving.
- **Approve** the changes.
- **Request changes** that should be addressed before merge.

Actual merge eligibility depends on repository permissions and rules. An approval alone does not guarantee that a PR can merge.

### What to review in SQL/ETL PRs

| Review area | Questions |
|---|---|
| Correctness | Does the SQL return the intended rows? |
| Incremental logic | Are timestamps, boundaries and retries handled safely? |
| Performance | Are indexes, execution plans and row counts considered? |
| Data quality | Are nulls, duplicates and unexpected values handled? |
| Deployment | Is the change reversible? Are dependencies documented? |
| Security | Are credentials and sensitive data excluded? |
| Testing | Are test steps and results included? |

**SSIS-specific tip:** A `.dtsx` file is XML-based. Even when the diff looks acceptable, validate package structure, connection managers and execution in SSDT or the relevant test environment.

## 5. Responding to review feedback

Suppose a reviewer asks you to avoid a hard-coded date range.

1. Make the correction on the **same feature branch**.
2. Test the change.
3. Commit and push:

```bash
git add SQL-Server/usp_LoadCustomer_Example.sql
git commit -m "Address review feedback on watermark handling"
git push
```

4. The existing PR updates automatically with the new commit.
5. Reply to the review comment with what changed; request re-review if needed.

**Interview answer:** I address feedback on the PR branch, commit and push the fix, then communicate the resolution and wait for required checks and approvals.

## 6. Draft PRs vs ready-for-review PRs

- **Draft PR:** Signals that work is in progress and not yet ready to merge.
- **Ready for review:** Indicates the author wants feedback and merge consideration.

Use a draft PR when you want early visibility or automated checks before requesting formal review.

## 7. Branch protection and rulesets

Repositories can enforce policies such as:

- Require a pull request before merging.
- Require a specified number of approvals.
- Require status checks to pass.
- Require resolution of review conversations.
- Restrict who can push or merge.

These are **configurable**; do not assume every repository has the same requirements. GitHub may use branch protection rules or repository rulesets.

**Interview question:** Why protect `main`?  
**Answer:** To reduce the chance of unreviewed or untested changes entering the stable code line.

## 8. PR checks and CI/CD

A CI workflow can run when a PR is opened or updated. Depending on the repository, checks might include:

```text
Push feature branch
        |
Open / update pull request
        |
    CI checks
  /     |      \
Lint  SQL tests  Security checks
  \     |      /
   Review / approval
        |
      Merge
        |
 Optional deployment pipeline
```

For SQL Server and SSIS, CI might validate scripts, build database projects, run unit tests, or build SSIS solutions where compatible build tooling is configured. Do not claim those checks exist unless the repository actually defines them.

## 9. Merge methods

| Method | Result | When useful |
|---|---|---|
| Create a merge commit | Preserves feature branch ancestry | Teams wanting explicit branch history |
| Squash and merge | Combines PR changes into one commit on base | Many small work-in-progress commits |
| Rebase and merge | Replays commits onto base | Linear history without a merge commit |

Available methods depend on repository settings. Rebasing rewrites commit IDs; coordinate carefully when working on shared branches.

### After merging

```bash
git switch main
git pull --ff-only origin main
git branch -d feature/optimize-customer-load
```

Delete the remote feature branch in GitHub if it is no longer needed. If the repository offers **Delete branch** after merging, you can use it.

## 10. Handling conflicts in a PR

If GitHub reports that the PR cannot merge automatically:

1. Fetch or update the latest `main` locally.
2. Switch to your feature branch.
3. Merge `main` into it (or rebase if your team permits).
4. Resolve conflicts and test the result.
5. Push the updated feature branch.

```bash
git switch main
git pull --ff-only origin main
git switch feature/optimize-customer-load
git merge main
# Resolve conflicted files, then:
git add SQL-Server/usp_LoadCustomer_Example.sql
git commit
git push
```

Only run the `git add` and `git commit` conflict-resolution steps if a merge conflict actually occurred. A clean merge may complete automatically; then simply push.

## 11. Interview questions and answers

1. **What is a pull request?** A proposal to integrate changes, with review and validation before merge.
2. **Does opening a PR merge code?** No; it starts a review and integration workflow.
3. **What are base and compare branches?** Base is the destination; compare/head is the source of proposed changes.
4. **What is a draft PR?** A PR marked not ready for final review or merge.
5. **How do you update an existing PR?** Commit and push more changes to its source branch.
6. **What is a code review?** Another developer's examination of changes for quality and risk.
7. **What does 'request changes' mean?** A reviewer has identified issues that should be addressed before merge.
8. **Does approval always allow merging?** No; other required checks, approvals or permissions may apply.
9. **What is a protected branch?** A branch with enforced restrictions such as required PRs and checks.
10. **What is a required status check?** A configured check that must pass before merging.
11. **What happens when a PR has conflicts?** Resolve them and update the branch before merging.
12. **What is squash merging?** Combining a PR's changes into one commit on the base branch.
13. **What is rebase merging?** Replaying commits on the base branch without a merge commit.
14. **Can a PR trigger CI?** Yes, if workflows are configured to run for PR events.
15. **How do you review an SSIS PR?** Inspect the diff, validate XML/package structure, and test the package.
16. **What should a good PR description contain?** Purpose, summary, validation, risks and dependencies.
17. **Can you request multiple reviewers?** Yes, subject to permissions and repository settings.
18. **Should secrets appear in a PR?** No; keep passwords, tokens and connection secrets out of Git history.
19. **What is the difference between PR and deployment?** A PR proposes code integration; deployment applies code to an environment.
20. **What happens after merging?** Update your local base branch, clean up feature branches, and follow deployment procedures if applicable.

## 12. Scenario-based interview answer

**Question:** Your team maintains data warehouse stored procedures. How would you deliver a performance fix safely?

**Sample answer:**

> I would branch from the latest `main`, make the change in a focused commit, and validate SQL correctness and performance in a non-production environment. I would push the branch and create a pull request documenting the issue, the changes, the test results, and rollback considerations. I would respond to review feedback and ensure required CI checks pass. Once approved, I would merge according to the team's branch rules. Deployment to SQL Server would then follow our controlled release process, with post-deployment validation and monitoring.

## 13. Hands-on assignment

- [ ] Create a branch `feature/sql-review-practice`.
- [ ] Add a sample `.sql` file.
- [ ] Commit and push the branch.
- [ ] Open a draft PR against `main`.
- [ ] Add a clear PR description and test checklist.
- [ ] Mark it ready for review.
- [ ] Inspect the **Files changed** tab.
- [ ] Merge using an allowed method when ready.
- [ ] Update local `main` and delete the completed feature branch.

## 14. Quick cheat sheet

```bash
git switch main
git pull --ff-only origin main
git switch -c feature/sql-review-practice
git status
git add SQL-Server/example.sql
git diff --cached
git commit -m "Add SQL review example"
git push -u origin feature/sql-review-practice
# Open a PR in GitHub's web interface
git switch main
git pull --ff-only origin main
```

## Next tutorial

**Tutorial 03: Git Merge Conflicts, Practical Exercises and Troubleshooting**

---

*Educational examples only. Never upload company-confidential scripts, credentials, production data or connection strings to a personal or public GitHub repository.*
