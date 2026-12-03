# Git Tutorials

Welcome to the **Git** section of my technical learning repository. This folder contains beginner-friendly notes, practical commands, hands-on exercises, and interview preparation material about Git and GitHub.

## What is Git?

**Git** is a distributed version control system used to track changes in files, collaborate with others, and manage different versions of a project.

**GitHub** is a hosting and collaboration platform for Git repositories. Git works locally without GitHub.

## Topics covered

1. Git fundamentals and installation
2. Creating and cloning repositories
3. Tracking changes: `add`, `commit`, and `status`
4. Branching and merging
5. Working with remotes: `fetch`, `pull`, and `push`
6. Pull requests and code reviews
7. Resolving merge conflicts
8. Git best practices and interview questions

## Essential Git commands

| Command | Purpose |
|---|---|
| `git init` | Initialize a local repository |
| `git clone <url>` | Clone a remote repository |
| `git status` | Show working tree and staging status |
| `git add <file>` | Stage a file |
| `git commit -m "message"` | Save a commit |
| `git log --oneline` | View concise commit history |
| `git switch -c feature-name` | Create and switch to a branch |
| `git switch main` | Switch to the main branch |
| `git merge feature-name` | Merge a branch into the current branch |
| `git fetch` | Download remote changes without merging |
| `git pull` | Fetch and integrate remote changes |
| `git push` | Publish local commits to a remote |

## Example workflow

```bash
# Clone an existing repository
git clone <repository-url>
cd <repository-folder>

# Create a feature branch
git switch -c feature/update-notes

# Edit or add files, then review and commit
git status
git add README.md
git commit -m "Update Git notes"

# Push the new branch to GitHub
git push -u origin feature/update-notes
```

Open a pull request on GitHub to review and merge the changes into `main`.

## Interview quick questions

**Q: What is the difference between Git and GitHub?**  
Git tracks file history; GitHub hosts Git repositories and adds collaboration features.

**Q: What is a branch?**  
A movable pointer to a line of development, useful for isolating work.

**Q: What is the difference between `git fetch` and `git pull`?**  
`fetch` downloads remote updates; `pull` downloads and integrates them into the current branch.

**Q: What is a merge conflict?**  
A conflict occurs when Git cannot automatically reconcile competing changes and requires manual resolution.

## Learning goal

Build confidence using Git for everyday development, data engineering projects, version control, collaboration, and technical interviews.

---

*Part of the [tech-tutorials](https://github.com/prathimanishanth-lab/tech-tutorials) learning repository.*
