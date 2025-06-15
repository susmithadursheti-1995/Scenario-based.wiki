1. Explain the difference between rebasing and merge in Git?

In Git, rebasing and merging are two different ways to integrate changes from one branch into another. They achieve similar goals but have distinct mechanisms and effects.

Merge

- Used to combine two branches by creating a new merge commit that ties the histories together.

- Preserves the existing branch history, keeping the original commits intact.

- Useful when maintaining a complete and readable history, especially in collaborative projects.

- Example:

git checkout feature-branch
git merge main


- This creates a merge commit showing when the branches were combined.

Rebase- Instead of creating a merge commit, it rewrites history by moving your branch onto a new base.

- Applies each commit from the feature branch onto the latest main branch sequentially.

- Creates a linear history, eliminating unnecessary merge commits.

- Example:

git checkout feature-branch

git rebase main

- This replays the feature branch’s commits on top of main, avoiding unnecessary branching.

When to Use What?- Use merge when you want to preserve history and see when branches diverged and merged.

- Use rebase when you prefer a cleaner, linear history and don't mind modifying commits.

Both methods have their place. Merging is more forgiving, while rebasing is powerful but requires caution—especially if working in a shared repository. Need more insights? I'm here!