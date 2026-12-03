# Git Tutorials and Interview Preparation

Welcome to the **Git** section of my [tech-tutorials](https://github.com/prathimanishanth-lab/tech-tutorials) repository. These notes focus on practical Git workflows, collaboration through GitHub, and technical interview preparation.

## Tutorial index

The following tutorials are shown in the Git folder. Follow them in this suggested learning order.

| Order | Tutorial | What you'll learn |
|---|---|---|
| 1 | [Git Branching Tutorial](Git-Branching-Tutorial.md) | Branch creation, switching, merging, and common commands. |
| 2 | [Git Merge Conflicts Tutorial](Git-Merge-Conflicts-Tutorial.md) | Why conflicts occur and how to resolve them. |
| 3 | **Git Pull Requests and Code Reviews** | Opening pull requests, reviewing changes, and merging collaboratively. See the `Git-Pull-Requests-and-Code-Re...` file in this folder. |
| 4 | **Git Branching, Pull Requests, and CI...** | Connecting branch-based development to collaboration and CI workflows. See the `Git-Branching-Pull-Requests-CI...` file in this folder. |

> **Link note:** The last two filenames are truncated in the available folder screenshot, so their exact filenames cannot be confirmed. They are listed by topic rather than given potentially broken links. Once you copy their full names, replace their descriptions with links using `[Tutorial title](Exact-Filename.md)`.

## What is Git?

**Git** is a distributed version control system that tracks file changes and supports branching, merging, and collaboration. **GitHub** hosts Git repositories and provides pull requests, reviews, and automation features.

## Essential commands

| Command | Purpose |
|---|---|
| `git status` | Check working tree and staged changes |
| `git add <file>` | Stage a change |
| `git commit -m "message"` | Record a commit |
| `git switch -c feature-name` | Create and switch to a branch |
| `git switch main` | Return to the main branch |
| `git merge feature-name` | Merge a branch into the current branch |
| `git fetch` | Download remote updates without integrating them |
| `git pull` | Fetch and integrate remote changes |
| `git push` | Publish commits to a remote |

## Example workflow

```bash
git clone <repository-url>
cd <repository-folder>
git switch -c feature/update-docs
# Edit files
git status
git add .
git commit -m "Update documentation"
git push -u origin feature/update-docs
```

Then open a pull request on GitHub, request a review, and merge when approved.

## Quick interview questions

**1. What is the difference between Git and GitHub?**  
Git is the version control tool; GitHub is a repository hosting and collaboration platform.

**2. Why use branches?**  
To work on changes independently before integrating them into the main codebase.

**3. What is a pull request?**  
A proposal to merge changes, allowing discussion, review, and automated checks.

**4. What is a merge conflict?**  
A situation in which Git cannot automatically reconcile competing changes.

**5. How do `git fetch` and `git pull` differ?**  
`fetch` downloads remote updates; `pull` also integrates them into the current branch.

## Scope of this folder

The index above reflects the **four tutorials visible in the folder screenshot**. Git installation and general fundamentals may be useful future additions, but are not listed as existing tutorial files here.

---

**Goal:** Build practical Git and GitHub skills for software development, data engineering, DevOps, and technical interviews.
