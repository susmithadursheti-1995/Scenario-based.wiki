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

4. Tell about the commands git reset — mixed and git merge — abort?.

git reset — mixed is used to undo changes made in the working directory and staging area.

git merge — abort helps stop the merge process and return back to the state before the merging began.

5. How will you find a list of files that has been modified in a particular commit?

To find the list of files modified in a particular commit in Git, you can use the following command:

git show --name-only <commit-hash>

Explanation:

- git show <commit-hash> displays details about the commit, including changes made.

- --name-only ensures only the file names that were changed are listed, without showing the diff.

Alternative Approach:

You can also use:

git diff --name-only <commit-hash>^ <commit-hash>


- This compares the commit with its previous one (commit-hash^), listing only the changed files.

6. How will you fix a broken commit? What command you will use?

Let me know if you’d like further clarification or variations of this command!

Fixing a broken commit in Git depends on the issue, but here are common approaches:

1. Amend the Last Commit (Fix Commit Message or Add/Remove Changes)

If you need to edit the last commit, you can use:

git commit --amend

- Opens the commit message editor, allowing you to change it.

- Includes newly staged changes in the same commit.

To fix a commit message directly:

git commit --amend -m "New commit message"

In Git, stash is a powerful feature that temporarily saves changes that haven’t been committed, allowing you to work on something else without losing progress.

How Git Stash Works

Imagine you’re in the middle of making changes but need to switch branches or pull updates before committing. Instead of committing unfinished work, you can stash it:

git stash

- Stores uncommitted changes safely.

- Returns the working directory to a clean state.

Viewing Stashed Changes

To see the saved stashes:

git stash list

- Displays all stashed changes with identifiers like stash@{0}, stash@{1}, etc.

Applying Stashed Changes

To bring back the most recent stash:

git stash apply

- Keeps the stash after applying, allowing reuse.

Or, apply and remove it:

git stash pop

- Applies the stash and deletes it from the list.

Removing a Specific Stash

If you want to discard a particular stash:

git stash drop stash@{1}

When to Use Git Stash?

- When switching branches temporarily.

- When pulling latest changes before committing work.

- When organizing unfinished work without committing.

Would you like an example scenario where stash is particularly useful? Let me know!

8. Explain about “git cherry-pick”?

This command enables you to pick up commits from a branch within a repository and apply it to another branch. This command is useful to undo changes when any commit is accidentally made to the wrong branch. Then, you can switch to the correct branch and use this command to git cherry-pick the commit.

9. Can you tell the difference between git pull and git fetch?

Git pull command pulls new changes or commits from a particular branch from your central repository and updates your target branch in your local repository. (Git pull = git fetch + git merge)

Git fetch is also used for the same purpose but it works in a slightly different way. When you perform a git fetch, it pulls all new commits from the desired branch and stores it in a new branch in your local repository. If you want to reflect these changes in your target branch, git fetch must be followed with a git merge.

10. What is origin in Git?

Origin refers to the remote repository that a project was originally cloned from and is used instead of the original repository’s URL.

11. What is the difference between resetting and reverting?
git reset changes the state of the branch to a previous one by removing all of the states after the desired commit,

git revert does it through the creation of new reverting commits and keeping the original one intact.

12. What is ‘staging area’ or ‘index’ in Git?
That before completing the commits, it can be formatted and reviewed in an intermediate area known as ‘Staging Area’ or ‘Index’. Every change is first verified in the staging area and then that change is committed to the repository.

![image](https://github.com/user-attachments/assets/be7d6ae9-22c1-453f-9f4f-805003fe6816)

If you've accidentally deleted a Git branch, you can often recover it using Git reflog, which tracks changes to branch tips.

Steps to Recover a Deleted Branch

- Find the Last Commit of the Deleted Branch

Run:

git reflog

- This shows a history of recent actions, including branch deletions.

- Look for the commit hash where the branch was last active.

- Restore the Branch Using the Commit Hash

Once you find the commit hash, recreate the branch:

git checkout -b <branch-name> <commit-hash>


- This creates a new branch pointing to the last known commit.

Alternative Approach

If you remember the branch name but not the commit hash, you can try:

git log --all --decorate --oneline --graph

- This helps visualize all commits and find the missing branch.

14. What is Head in Git?

Git maintains a variable for referencing, called HEAD to the latest commit in the recent checkout branch. So if we make a new commit in the repo then the pointer or HEAD is going to move or change its position to point to a new commit.

Basic Git Commands — Refresh your mind once again

git init: creating a new repository.

git clone: to copy or check out the working repository.

git pull: fetch the code already in the repository.

git push: sending the changes to the master branch.

git add: It adds file changes in an existing directory to index.

git commit –m [type in a message] — It is used to snapshot or record a file.

git diff [first branch] [second branch] — it is used to display the differences present between the two branches.

git rest [commit] — It is used to undo all the changes that have been incorporated as a part of a commit after a specified commit has taken place.

git reset –hard [commit] — This command is used to discard all the history and takes us to the last specified commit.

git log –follow [file] — his is similar to that of git log with the additional difference that it lists the version history for a particular file.

git show [commit] — This is used to display the metadata and all the content related changes of a particular commit.

git tag [commitID] — This is used to give particular tags to the code commits.

git branch [branch-name] — This is used to create a new branch.

git branch –d [branch name] — It is used to delete the current branch name specified.

git checkout [branch-name] — It is helpful in switching from one branch to another.

git status: To know the comparison between the working directories and index.