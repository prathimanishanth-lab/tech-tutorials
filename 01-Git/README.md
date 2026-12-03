# Git Tutorials and Practical Learning

Welcome to the **Git** learning section of my [tech-tutorials repository](https://github.com/prathimanishanth-lab/tech-tutorials). This folder contains hands-on tutorials and technical learning notes covering Git branching, pull requests, code reviews, merge conflicts, and CI/CD workflows.

## Tutorials

The links below match the four Markdown tutorial files in this folder.

| Learning order | Tutorial | Topics covered |
|---|---|---|
| 1 | [Git Branching Tutorial](Git-Branching-Tutorial.md) | Branch creation, switching, merging, and branch-based development. |
| 2 | [Git Merge Conflicts Tutorial](Git-Merge-Conflicts-Tutorial.md) | Understanding, resolving, and preventing merge conflicts. |
| 3 | [Git Pull Requests and Code Reviews Tutorial](Git-Pull-Requests-and-Code-Reviews-Tutorial.md) | Pull requests, reviewing changes, and collaborative development. |
| 4 | [Git Development Workflow and CI/CD](Git-Development-Workflow-CICD.md) | How branching and pull requests fit into CI/CD workflows. |

> If the fourth file has not yet been renamed, change the link above back to `Git-Branching-Pull-Requests-CICD.md` until the rename is complete.

## What is Git?

**Git** is a distributed version control system that tracks changes to files and helps developers collaborate. **GitHub** is a platform for hosting Git repositories, reviewing changes through pull requests, and automating workflows.

## Recommended learning path

1. **Branching:** Learn how to isolate work in feature branches.
2. **Merge conflicts:** Practice reconciling competing changes.
3. **Pull requests and reviews:** Learn to propose, review, and merge changes in GitHub.
4. **CI/CD integration:** Understand how automated checks support branch and pull request workflows.

## Essential Git commands

| Command | Description |
|---|---|
| `git status` | Check the current working tree and staging area. |
| `git branch` | List local branches. |
| `git switch -c feature-name` | Create and switch to a new branch. |
| `git switch main` | Switch to the main branch. |
| `git add <file>` | Stage a file. |
| `git commit -m "message"` | Save staged changes as a commit. |
| `git fetch` | Download updates from a remote without integrating them. |
| `git pull` | Fetch and integrate remote changes. |
| `git merge feature-name` | Merge the named branch into the current branch. |
| `git push` | Publish local commits to a remote. |

## Example: feature branch to pull request

```bash
# Clone the repository
git clone https://github.com/prathimanishanth-lab/tech-tutorials.git
cd tech-tutorials

# Start a feature branch
git switch -c feature/update-git-notes

# Edit files, then stage and commit
git status
git add Git/README.md
git commit -m "Improve Git tutorial index"

# Push your branch
git push -u origin feature/update-git-notes
```

On GitHub, open a pull request from the feature branch, review the changes, and merge after checks and approvals as appropriate.

## Knowledge Check: Questions and Answers

**1. What is the difference between Git and GitHub?**  
Git is the version control system; GitHub hosts repositories and provides collaboration features.

**2. Why use Git branches?**  
Branches allow independent work on features or fixes without immediately changing the main development line.

**3. What causes a merge conflict?**  
Git cannot automatically combine certain competing changes, so a developer must resolve them.

**4. What is a pull request?**  
A proposal to merge changes that supports discussion, code review, and automated checks.

**5. How does Git connect to CI/CD?**  
A push or pull request can trigger automated workflows that build, test, or validate code before deployment.

**6. What is the difference between `git fetch` and `git pull`?**  
`git fetch` downloads remote changes; `git pull` fetches and integrates them into the current branch.

## Repository structure

```text
tech-tutorials/
└── Git/
    ├── Git-Development-Workflow-CICD.md
    ├── Git-Branching-Tutorial.md
    ├── Git-Merge-Conflicts-Tutorial.md
    ├── Git-Pull-Requests-and-Code-Reviews-Tutorial.md
    └── README.md
```

---

**Learning goal:** Build practical Git and GitHub skills for data engineering, software development, DevOps, and collaborative technical projects.
