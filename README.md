# Git & GitHub Version Control Task

## Task Overview
This repository serves as the final deliverable for the Git & GitHub version control essentials task. It demonstrates proficiency in initializing repositories, staging, committing, branching, and opening pull requests.

## Acceptance Criteria Checklist

- [x] **Deliverable:** GitHub repo showing commit history, branches, and a merged PR.
- [x] **Created at least 2 branches and merged them via PR:** Created `feature-branch-1` and `feature-branch-2`, both of which were successfully merged into the `main` branch via GitHub Pull Requests.
- [x] **Resolved at least one merge conflict:** Intentionally edited the same line of code in `index.txt` across two different branches. The resulting merge conflict was manually resolved during the Pull Request process on GitHub.
- [x] **Explain the difference between merge and rebase:**
  * **Git Merge:** Combines two branches by creating a new "merge commit." It is non-destructive and preserves the exact chronological history of all commits, though it can create a complex, diverging commit history.
  * **Git Rebase:** Rewrites project history by moving the entire feature branch to begin at the very tip of the main branch. This creates a clean, straight, linear line of commits, but you lose the historical context of exactly when the feature branch commits were originally made.
