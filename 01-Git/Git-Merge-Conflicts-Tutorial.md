# Git Merge Conflicts: Practical Tutorial and Troubleshooting Guide

**Tutorial 03 | Beginner to Advanced**  
**For:** SQL Server, SSIS, ETL, Data Warehousing and BI professionals

## What you will learn
- Why Git merge conflicts occur and how to recognize them.
- How to resolve conflicts in a SQL script safely.
- How conflicts differ during merge, rebase and cherry-pick.
- How to abort an operation, use VS Code, and prevent avoidable conflicts.
- How to handle real-world conflict resolution scenarios.

## 1. What is a merge conflict?

Git can automatically merge many independent edits. A **merge conflict** happens when it cannot decide how to reconcile competing changes, such as two branches editing the same lines, or one branch deleting a file another branch modified.

A conflict does **not** mean Git has lost your changes. It pauses the integration and asks you to resolve the affected files.

### Example

`main` contains:

```sql
SELECT CustomerID, CustomerName
FROM dbo.Customer;
```

A feature branch changes that same line to:

```sql
SELECT CustomerID, CustomerName, Email
FROM dbo.Customer;
```

Another branch changes it to:

```sql
SELECT CustomerID, CustomerName, ModifiedDate
FROM dbo.Customer;
```

Depending on the common ancestor and edits, Git may be unable to choose a result.

## 2. Understand conflict markers

A conflicted file can look like:

```text
<<<<<<< HEAD
SELECT CustomerID, CustomerName, ModifiedDate
=======
SELECT CustomerID, CustomerName, Email
>>>>>>> feature/customer-email
FROM dbo.Customer;
```

- `<<<<<<< HEAD`: one side of the conflict (typically the currently checked-out branch during a merge).
- `=======`: separates the competing versions.
- `>>>>>>> feature/customer-email`: the other side.

**Do not commit the markers.** Edit the file into valid final SQL, for example:

```sql
SELECT CustomerID, CustomerName, Email, ModifiedDate
FROM dbo.Customer;
```

Combining both columns is only correct if the requirement calls for both. Review the intended logic rather than automatically keeping everything.

## 3. Hands-on lab: reproduce a conflict safely

Use a **new local practice repository** so you do not affect your real projects. Commands below run in Git Bash or a terminal. Git must be installed and your author name/email configured.

### Step 1: Create a disposable repository

```bash
mkdir git-conflict-lab
cd git-conflict-lab
git init -b main
printf 'SELECT CustomerID, CustomerName\nFROM dbo.Customer;\n' > Customer.sql
git add Customer.sql
git commit -m "Add baseline customer query"
```

### Step 2: Change the feature branch

```bash
git switch -c feature/customer-email
printf 'SELECT CustomerID, CustomerName, Email\nFROM dbo.Customer;\n' > Customer.sql
git add Customer.sql
git commit -m "Include customer email"
```

### Step 3: Make a conflicting change on main

```bash
git switch main
printf 'SELECT CustomerID, CustomerName, ModifiedDate\nFROM dbo.Customer;\n' > Customer.sql
git add Customer.sql
git commit -m "Include customer modified date"
```

### Step 4: Merge the feature branch

```bash
git merge feature/customer-email
```

Git should stop with a conflict in `Customer.sql`.

### Step 5: Inspect the conflict

```bash
git status
git diff -- Customer.sql
```

Open `Customer.sql` in your text editor. Replace the entire contents with:

```sql
SELECT CustomerID, CustomerName, Email, ModifiedDate
FROM dbo.Customer;
```

### Step 6: Finish the merge

```bash
git add Customer.sql
git diff --cached
git commit -m "Merge customer email and modified date changes"
git log --oneline --graph --all
```

**Validation:** Confirm the file has no conflict markers and the query matches the intended requirements. In a real SQL Server project, test syntax, expected rows and performance in a safe environment.

## 4. How to check unresolved conflicts

```bash
git status
git diff --name-only --diff-filter=U
```

The second command lists paths with unresolved merge conflicts. After resolving and staging all affected files, `git status` should no longer report unmerged paths.

To search for leftover conflict markers in tracked files, inspect suspicious files or use:

```bash
git grep -n -e '^<<<<<<< ' -e '^=======$' -e '^>>>>>>> '
```

Review results because legitimate text files could contain similar strings.

## 5. Abort a merge if you need to start again

While a merge is in progress:

```bash
git merge --abort
```

This generally attempts to restore the pre-merge state, but pre-existing uncommitted edits can complicate recovery. Best practice: commit or safely stash your work before starting integration. Avoid `git reset --hard` unless you fully understand that it discards changes.

## 6. Merge conflicts vs rebase conflicts

**Merge:** integrates branch histories. When a conflict occurs, edit files, stage them and complete the merge with `git commit` (or `git merge --continue`).

```bash
git merge main
# If conflicted: resolve files
git add Customer.sql
git merge --continue
```

**Rebase:** replays commits onto a new base. It can stop at each conflicting commit:

```bash
git rebase main
# If conflicted: resolve files
git add Customer.sql
git rebase --continue
```

To abandon a rebase:

```bash
git rebase --abort
```

**Important:** Rebase rewrites replayed commit IDs. Avoid rebasing published commits that teammates depend on without coordination.

**Cherry-pick:** also can conflict when applying a selected commit:

```bash
git cherry-pick <commit-id>
# If conflicted: resolve, then stage
git add Customer.sql
git cherry-pick --continue
# Or: git cherry-pick --abort
```

Use the continuation command for the operation actually in progress; do not mix merge, rebase and cherry-pick commands.

## 7. Resolving conflicts in VS Code

1. Open the repository folder in VS Code.
2. Open **Source Control** and select the conflicted file.
3. Use the merge editor, if offered, to inspect **Current**, **Incoming** and the **Result**.
4. Choose or manually edit the intended final result.
5. Save the file and verify it contains no markers.
6. Test the code, stage the resolved file, and complete the Git operation.

Button labels and merge-editor layout can vary by VS Code version. Always inspect the final result instead of trusting a single accept button.

## 8. Special considerations for SQL Server and SSIS

### Stored procedures
- Review whether both developers changed joins, filters, aliases or parameters.
- Confirm object names and schema dependencies.
- Test correctness and performance with representative data.
- Ensure deployment scripts are safe to rerun where required.

### SSIS packages (`.dtsx`)
- `.dtsx` files contain XML and may have extensive metadata changes.
- A text-level merge can produce XML that parses but still breaks the package.
- Prefer coordinating ownership of heavily edited packages when possible.
- Open the merged package in SSDT and validate connections, mappings and execution in a test environment.

### Data warehouse ETL
- Check incremental watermark boundaries, duplicate handling and delete logic.
- Confirm SQL and SSIS changes are compatible with the target schema.
- Keep credentials and production connection strings out of public repositories.

## 9. Common troubleshooting cases

| Symptom | Likely cause | Next step |
|---|---|---|
| `CONFLICT (content)` | Overlapping content edits | Open file, resolve, stage and continue |
| `CONFLICT (modify/delete)` | One branch changed a file that another deleted | Decide whether to keep or delete; stage the decision |
| `You have unmerged paths` | Conflicts remain unresolved | Run `git status` and resolve each path |
| `MERGE_HEAD exists` | Previous merge not completed | Finish or abort the existing merge |
| Rebase stops repeatedly | Different replayed commits conflict | Resolve each stop, then `git rebase --continue` |
| PR says conflicts must be resolved | Feature branch and base cannot merge automatically | Update feature branch, resolve locally, push |
| SQL works but SSIS package fails | Semantic or metadata issue after merge | Reopen and validate in SSDT; run package tests |

## 10. Avoiding unnecessary conflicts

1. Pull or fetch updates regularly, and start new work from an up-to-date base.
2. Keep feature branches short-lived and changes focused.
3. Avoid unrelated formatting changes in the same PR.
4. Coordinate edits to shared SQL scripts and SSIS packages.
5. Review diffs before committing and pushing.
6. Prefer small, reviewable pull requests.
7. Add automated checks and test the integrated result.

Conflicts cannot always be prevented, and a conflict-free merge does not guarantee correct behavior.

## 11. Knowledge check: questions and answers

1. **What is a merge conflict?** Git cannot automatically reconcile competing changes during integration.
2. **When does it occur?** Commonly when the same lines are changed differently or a file is modified on one side and deleted on another.
3. **How do you identify conflicted files?** `git status` or `git diff --name-only --diff-filter=U`.
4. **What are conflict markers?** Delimiters showing competing content versions.
5. **What does `HEAD` mean in a merge conflict?** Usually the currently checked-out branch's side of the merge.
6. **How do you resolve a conflict?** Inspect intent, edit final content, test, stage, and continue the operation.
7. **How do you finish a merge after resolving?** `git add ...` then `git merge --continue` or `git commit`.
8. **How do you cancel a merge?** `git merge --abort`.
9. **How do you continue a conflicted rebase?** `git add ...` then `git rebase --continue`.
10. **How do you cancel a rebase?** `git rebase --abort`.
11. **Can a fast-forward merge conflict?** A true fast-forward does not reconcile divergent edits, so it does not produce a content merge conflict.
12. **Does a clean merge guarantee working code?** No. Semantic conflicts can still exist.
13. **What is a modify/delete conflict?** One branch deletes a file while the other modifies it.
14. **How do you handle a conflict in a pull request?** Resolve on the feature branch and push the update.
15. **Should you always accept both changes?** No. The final code must satisfy requirements and tests.
16. **What is `ours` vs `theirs`?** Labels for sides of a conflict; their interpretation can be counterintuitive during rebase.
17. **Why is rebasing shared branches risky?** It rewrites commit history and can disrupt collaborators.
18. **How do you resolve SSIS merge conflicts?** Review XML changes carefully and validate the merged package in SSDT.
19. **How do you reduce conflicts?** Small PRs, frequent synchronization, and coordination.
20. **What should you consider for production safety?** Merge source code in Git, then test and deploy via controlled processes; Git merging itself does not update a database.

## 12. Real-world scenario: resolving conflicting ETL changes

**Scenario:** Two developers modified the same ETL stored procedure. Your pull request has conflicts. What do you do?

**Resolution approach:**

> First, check the target branch and inspect the conflicted files. Update the feature branch with the latest mainline changes and resolve each conflicting SQL section based on the intended business logic, rather than simply accepting one side. Run syntax, functional and performance checks in a non-production environment. After staging and completing the merge, push the updated branch, document the resolution in the PR and request re-review if needed. Merge only once required checks and approvals are satisfied.

## 13. Practice checklist

- [ ] Reproduce the local conflict using the lab.
- [ ] Identify conflict markers.
- [ ] Resolve both changes into valid SQL.
- [ ] Stage and complete the merge.
- [ ] Inspect `git log --oneline --graph --all`.
- [ ] Repeat the lab and practise `git merge --abort` before resolving.
- [ ] Explain the difference between merge and rebase conflict resolution.
- [ ] Describe how you would validate a conflicted SSIS package.

## 14. Quick cheat sheet

```bash
git status
git diff --name-only --diff-filter=U
git diff -- Customer.sql
# Resolve file in an editor
git add Customer.sql
git merge --continue       # when merging
# git rebase --continue    # when rebasing
# git cherry-pick --continue  # when cherry-picking
git merge --abort          # cancel merge in progress
git rebase --abort         # cancel rebase in progress
git log --oneline --graph --all
```

## Next tutorial

**Tutorial 04: CI/CD Fundamentals for SQL Server, SSIS and Data Warehousing**

---

*This tutorial uses synthetic example SQL. Never publish company-confidential code, passwords, connection strings or production data in a personal GitHub repository.*
