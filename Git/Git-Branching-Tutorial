# Git Branching Tutorial

**Level:** Beginner to Advanced  
**Audience:** SQL Server, SSIS, ETL, Data Warehouse and BI professionals  
**Series:** Technical Interview Preparation | Tutorial 01

## Learning objectives

By the end of this tutorial, you will be able to create, switch, merge, rebase and delete Git branches; explain merge conflicts; publish feature branches; and answer Git interview questions.

## 1. What is Git branching?

A **branch** is a lightweight, movable pointer to a commit. It allows you to develop a feature or fix independently from the primary development line, usually `main`.

**SQL Server example:** You need to change `dbo.usp_LoadCustomer` to support incremental loads. Instead of changing the stable version immediately, create `feature/customer-incremental-load`, test your changes, then submit them for review.

```text
A---B---C                 main
         \
          D---E           feature/customer-incremental-load
```

Branches isolate **source code history**, not SQL Server databases or deployed production objects.

### Why use branches?
- Work on features and bug fixes in parallel.
- Keep unfinished changes out of `main`.
- Review and test changes before integration.
- Support pull requests and CI/CD pipelines.

## 2. Common branch types

| Branch | Typical purpose |
|---|---|
| `main` | Stable integrated code |
| `feature/customer-incremental-load` | New functionality |
| `bugfix/sales-calculation` | Normal defect correction |
| `hotfix/production-load` | Urgent production correction |
| `release/1.2` | Release preparation, if your team uses release branches |

Names are conventions, not special Git keywords.

## 3. Essential commands

> Run these in Git Bash, Terminal or another shell with Git installed, inside a local Git repository.

| Goal | Command |
|---|---|
| Check current branch | `git branch --show-current` |
| List local branches | `git branch` |
| List local and remote-tracking branches | `git branch -a` |
| Create branch only | `git branch feature/etl` |
| Switch to existing branch | `git switch feature/etl` |
| Create and switch | `git switch -c feature/etl` |
| Older create-and-switch syntax | `git checkout -b feature/etl` |
| Inspect working tree | `git status` |
| View graph | `git log --oneline --graph --all` |
| Publish new branch | `git push -u origin feature/etl` |
| Delete merged local branch | `git branch -d feature/etl` |
| Force-delete local branch | `git branch -D feature/etl` |
| Delete remote branch | `git push origin --delete feature/etl` |

**Interview distinction:** `git branch feature/etl` creates a branch but does **not** switch to it; `git switch -c feature/etl` does both.

## 4. Hands-on exercise: SQL Server ETL feature branch

### Prerequisites
- Git installed and configured with your name and email.
- A local clone of your own GitHub repository, for example `Technical-Interview-Preparation`.
- A remote named `origin` configured if you want to push to GitHub.

### Step 1: Enter your repository and update `main`

```bash
cd Technical-Interview-Preparation
git switch main
git pull --ff-only origin main
```

If you do not yet have a local clone, use the **Code** button in GitHub to copy your repository's clone URL, then run `git clone <your-repository-url>` and `cd Technical-Interview-Preparation`.

### Step 2: Create a feature branch

```bash
git switch -c feature/customer-incremental-load
git branch --show-current
```

### Step 3: Add a demonstration SQL file

Create a folder named `SQL-Server` and a file named `usp_LoadCustomer.sql` with:

```sql
CREATE OR ALTER PROCEDURE dbo.usp_LoadCustomer
AS
BEGIN
    SET NOCOUNT ON;

    SELECT CustomerID, CustomerName, ModifiedDate
    FROM dbo.Customer
    WHERE ModifiedDate >= DATEADD(DAY, -1, GETDATE());
END;
```

**Important:** This is a teaching example showing a modified-date filter, **not** a production-ready incremental loader. Reliable incremental ETL typically requires a persisted watermark, careful boundary handling, idempotent loading, and a plan for deletes and late-arriving updates. Do not run against production without review.

### Step 4: Stage and commit

```bash
git status
git add SQL-Server/usp_LoadCustomer.sql
git commit -m "Add demonstration customer incremental-load procedure"
```

### Step 5: Push the feature branch

```bash
git push -u origin feature/customer-incremental-load
```

### Step 6: Create a pull request on GitHub

1. Open your GitHub repository in a browser.
2. Select **Pull requests** > **New pull request**.
3. Set **base** to `main` and **compare** to `feature/customer-incremental-load`.
4. Review the changed files and add a clear description and test notes.
5. Select **Create pull request**.
6. After review and checks pass, merge according to your repository's rules.

## 5. Git merge

A merge integrates the histories of two branches. A merge may create a merge commit, or it may be a fast-forward when no merge commit is needed.

```bash
git switch main
git pull --ff-only origin main
git merge feature/customer-incremental-load
```

For shared repositories, prefer merging through an approved pull request rather than directly into a protected `main` branch.

## 6. Merge conflicts and resolution

Conflicts arise when Git cannot automatically reconcile overlapping edits or certain file operations.

A conflicted file may contain:

```text
<<<<<<< HEAD
SELECT CustomerID, CustomerName
=======
SELECT CustomerID, CustomerName, Email
>>>>>>> feature/customer
```

Resolve the file to the desired valid SQL, remove conflict markers, then:

```bash
git status
git add SQL-Server/usp_LoadCustomer.sql
git commit
```

The last command completes a normal conflicted merge. If you are rebasing instead, use `git rebase --continue` after staging. Always test the resulting SQL or SSIS package. SSIS `.dtsx` files contain structured XML and may need validation in SSDT even when Git reports a clean merge.

## 7. Merge vs rebase

| | Merge | Rebase |
|---|---|---|
| What happens | Combines histories | Replays commits on a new base |
| History | Preserves original ancestry | Produces linearized ancestry for replayed commits |
| Commit IDs | Existing commits are preserved | Replayed commits receive new IDs |
| Shared branches | Usually straightforward | Avoid rewriting commits others depend on |

```bash
# Incorporate main into your feature branch with a merge
git switch feature/customer-incremental-load
git merge main

# Alternative, not an additional required step:
# git rebase main
```

Do not run both alternatives blindly. Choose the workflow used by your team.

## 8. Deleting branches safely

After a branch is integrated:

```bash
git switch main
git pull --ff-only origin main
git branch -d feature/customer-incremental-load
git push origin --delete feature/customer-incremental-load
```

`-d` checks whether the branch is merged; `-D` bypasses that safety check and should be used carefully.

## 9. Scenario: two developers editing the same SSIS package

**Interview question:** You and another developer both modify the same `.dtsx` package. How do you manage the changes?

**Suggested answer:**
1. Create separate feature branches from the latest `main`.
2. Make small, focused commits and push regularly.
3. Open a pull request with test evidence.
4. Integrate the latest mainline changes and resolve any conflicts.
5. Reopen and validate the SSIS package in SSDT, including connections and package execution tests.
6. Merge only after review and pipeline checks pass.

## 10. Interview questions and concise answers

1. **What is a Git branch?** A movable reference to a commit, enabling independent development.
2. **Why use feature branches?** To isolate changes and enable review before integration.
3. **How do you create a branch?** `git branch feature/test`.
4. **How do you create and switch in one command?** `git switch -c feature/test`.
5. **What is the difference between `git branch` and `git switch`?** One manages branch references; the other changes the checked-out branch.
6. **How do you see your current branch?** `git branch --show-current`.
7. **How do you list remote-tracking branches?** `git branch -r`.
8. **What is a merge?** Integration of changes and histories from different branches.
9. **What is a merge conflict?** A change Git cannot reconcile automatically.
10. **How do you resolve a conflict?** Inspect, edit, remove markers, test, stage and finish merge/rebase.
11. **What is a fast-forward merge?** Moving the branch pointer forward without a merge commit when histories permit it.
12. **Merge versus rebase?** Merge combines ancestry; rebase replays commits onto a different base.
13. **What is a hotfix branch?** A branch used to develop an urgent fix.
14. **What is a protected branch?** A branch subject to repository rules, such as required reviews or checks.
15. **How do you delete a remote branch?** `git push origin --delete branch-name`.

## 11. Practice assignment

1. Create `feature/sql-performance`.
2. Add or edit a sample SQL script.
3. Run `git status` and review the diff with `git diff`.
4. Stage and commit your changes.
5. Push the branch to GitHub.
6. Create a pull request targeting `main`.
7. Explain what would happen if another developer edited the same SQL lines.

## 12. Quick revision cheat sheet

```bash
git branch
git branch -a
git switch main
git switch -c feature/sql-performance
git status
git add SQL-Server/example.sql
git commit -m "Improve sample SQL"
git push -u origin feature/sql-performance
git log --oneline --graph --all
git merge feature/sql-performance
git branch -d feature/sql-performance
```

## 13. Next tutorial

**Git Pull Requests:** code review, approvals, branch protection, and CI checks.

---

*Part of the Technical Interview Preparation tutorial series. Examples are for learning; do not upload confidential employer code, connection strings, credentials, or production data to a public repository.*
