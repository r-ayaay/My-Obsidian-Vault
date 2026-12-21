#git #cmd

Related:
- [[Protecting Github Commits]]

Git is the standard version control system used in nearly every modern software project. whether you're working solo, in a startup, or in a large development team. Knowing Git is essential for tracking code changes, collaborating safely, and managing different versions of a codebase

### Version Control
Git lets you track every change in your code — so you can go back, undo, or understand why something was changed.
### Safe Collaboration
You and your teammates can work on the same codebase at the same time without overwriting each other’s work — using branches, commits, and merges.
### Branching & Testing
You can test features in isolation without touching main production code — then merge them once they’re ready.
### History & Accountability
Every commit has an author and message. You can see who changed what, when, and why — which helps during debugging or code reviews.
### Industry Standard
Almost every company and open-source project uses Git. Tools like GitHub, GitLab, and Bitbucket are built around it.
### Disaster Recovery
You can recover from mistakes (with commands like revert, reset, or stash) instead of losing hours of work.

### Merge
"joins two or more development histories together”
```terminal
git merge branch-you-want-to-bring-in
```

### Rebase
"reapplies commits on top of another base branch”
```terminal
git rebase branch-you-want-to-set-as-base
```

Running git rebase with the -i flag begins an interactive rebasing session. Instead of blindly moving all of the commits to the new base, interactive rebasing gives you the opportunity to alter individual commits in the process. This lets you clean up history by removing, splitting, and altering an existing series of commits. It's like Git commit --amend on steroids.

```terminal
git rebase --interactive branch-you-want-to-set-as-base
```


### Branching
```terminal
git branch branch-name // create branch
git checkout branch-name // switch branches
git checout -b //create and switch to branch
git merge branch-name /// merge another branch into your current one
```

### Remote Repositories
```
git clone <url> // copy a remote repo to machine
git remote add origin <url> connect to a remote
git push // send local commits to remote
git pull // fetch and merge remote changes
git pull --rebase
```

### Status & Logs
```terminal
git status // shows current changes
git log // shows commit history
```


### Undoing Mistakes
```terminal
git reset // unstage changes or move HEAD
git revert // create a new commit that undoes a previous one
git stash // save work temporarily
```