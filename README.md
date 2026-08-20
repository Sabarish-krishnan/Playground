# Playground

## Foundations
- A **Git Repository (Repo)** is the project that Git manages and tracks over time.
- Files inside a repository can be either **tracked** (Git is monitoring them) or **untracked** (Git is unaware of them).
- **`git init`** is the first command used to convert a normal project folder into a Git repository. **`git init` only needs to be run once per project.** Running `git init` creates a hidden **`.git` folder**, which is the heart of Git. Never ever make any changes on the `.git`.
- The **`.git` folder stores the complete version history** of the project, including commits, branches, and metadata.
- **`git status`** is one of the most frequently used Git commands because it shows the current state of the repository. Before making commits, developers typically check **`git status`** to understand what has changed.
- A **commit** is a checkpoint/snapshot of your project at a specific point in time.
- The basic Git workflow is: Write → Add → Commit
- The **Staging Area** acts as a temporary holding area to review changes before committing.
- `git commit` moves staged changes into the **Local Repository (Repo)** and creates a snapshot.
- `git push` uploads commits from the **Local Repository** to **GitHub (Remote Repository)**.

```
Working Directory  
	|  
	| git add  
	v  
Staging Area  
	|  
	| git commit  
	v  
Local Repository  
	|  
	| git push  
	v  
GitHub (Remote Repository)
```
