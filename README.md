# Git Jafewoul ⚙️

A collection of very useful and little-known Git commands.

Version **FR** 👉🏽 **[here](translate/README-fr.md)**

![Made-In-Senegal](https://github.com/GalsenDev221/made.in.senegal/blob/master/assets/badge.svg)

## Contribute 🤝🏽

Also want to add a command that you find useful?
Feel free to **[fork](https://github.com/daoodaba975/git.jafewoul/fork)** the project to add your contribution ✨

### Configure your name and email

```properties
git config --global user.name "your_username"
git config --global user.email your_email_address
```

### Create and switch a branch (one line)

```properties
git checkout -b new_branch
# or
git switch -c new_branch
```

### Delete a branch present on the remote repo

```properties
git push origin --delete name_of_my_remote_branch
```

### Rename an existing branch

```properties
git branch -m old_branch new_branch
```

### Update the local repository of a specific branch

```properties
git pull origin my_branch
```

### Clone a specific branch

```properties
git clone -b name_of_my_remote_branch git_project_url
```

### Edit last commit message

```properties
git commit --amend
```

### Add (forgotten) files to last commit

```properties
git add my_file
# after
git commit --amend
```

### Show all commit information (hash, messages, dates, author)

```properties
git log
```

### Show information about a specific commit count

```properties
# replace N with the number of commits you want to display
git log -N
```

### Displays a set of commits according to a date slice

```properties
# date in YYYY-MM-DD format
git log --since=date --until=date
```

### Shows each commit by author (useful on group projects)

```properties
git shortlog
```

### Displays a graphical repository browser

```properties
# it can be thought of as a GUI wrapper for git log command
gitk
```

### Undo the last commit (soft)

```properties
# remove the last commit but keep all changes staged
git reset --soft HEAD^
```

### Undo the last two commits (soft)

```properties
# remove the last two commits but keep all changes staged
git reset --soft HEAD~2
```

### Undo commits and discard all changes (hard)

```properties
# discard changes and move HEAD back by one commit
git reset --hard HEAD^
```

### Search for a specific word or phrase in the files of a Git repository

```properties
# to search for all occurrences of "hello"
git grep "hello"
```

### fsck (File System Check) is used to verify the integrity of a Git repository

```properties
# detects and reports corrupted objects or broken links in the repository
git fsck
```

### Temporarily save your changes with a message

```properties
git stash push -m "work in progress"
```

Save tracked changes temporarily with a descriptive message. Untracked files are not included by default.

### List all stashes

```properties
git stash list
```

Display the list of saved stashes.

### Restore and remove the latest stash

```properties
git stash pop
```

Restore the latest stash and remove it from the stash list if the restoration succeeds.

### Show staged changes

```properties
git diff --staged
```

Display changes that are staged and ready to be committed.

### Show the latest commit

```properties
git show HEAD
```

Display details of the latest commit, including its changes.

### Show who changed each line of a file

```properties
git blame my_file
```

Display the author and commit responsible for each line of a file.

### Display the reference history

```properties
git reflog
```

Show the history of changes to HEAD in the local repository.

### Apply a specific commit to the current branch

```properties
git cherry-pick commit_hash
```

Apply the changes introduced by a specific commit to the current branch.

### Revert a specific commit

```properties
git revert commit_hash
```

Create a new commit that reverses the changes introduced by another commit.

### Work on multiple branches simultaneously

```properties
git worktree add ../other-folder other-branch
```

Create another working directory linked to the same repository, allowing you to work on multiple branches simultaneously.