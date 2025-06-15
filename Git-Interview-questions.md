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

2. Have you faced the situation where you resolve conflicts in Git? How?

A merge conflict is an event that takes place when Git is unable to automatically resolve differences in code between two commits. Git can merge the changes automatically only if the commits are on different lines or branches. Here are the steps that will help you resolve conflicts in Git:

1. The easiest way to resolve a conflicted file is to open it and make any necessary changes

2. After editing the file, we can use the git add a command to stage the new merged content

3. The final step is to create a new commit with the help of the git commit command

4. Git will create a new merge commit to finalize the merge

3. How to revert a commit that has already been pushed and made public?

There are two processes through which you can revert a commit:

1. Remove or fix the bad file in a new commit and push it to the remote repository. Then commit it to the remote repository using:

git commit –m “commit message”

2. Create a new commit to undo all the changes that were made in the bad commit. Use the following command:

git revert <commit id>