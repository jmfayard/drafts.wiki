# Real Developers Don't Use a git GUI. Instead they Copy/Paste From StackOverflow

40 git use cases problmeatic enough that they were stack-overflowed millions of times each 

... and their trivial solution in JetBrains IDEs: IntelliJ IDEA, Android Studio, WebStorm, PHPStorm, PyCharm, ReSharper Rider, CLion, RubyMine, AppCode, GoLand

```toc
```

## Introduction

TK

## [How do I undo the most recent local commits in Git?](https://stackoverflow.com/questions/927358/how-do-i-undo-the-most-recent-local-commits-in-git)

Git view:

- Select Commit 
- `Drop commit`

_11.4 million views_

## [How do I delete a Git branch locally and remotely?](https://stackoverflow.com/questions/2003505/how-do-i-delete-a-git-branch-locally-and-remotely)

Branch view:

- Select Branch
- `Delete`
- `Delete tracked branch`

_10.1m views_


## [How do I rename a local Git branch?](https://stackoverflow.com/questions/6591213/how-do-i-rename-a-local-git-branch)

Branch view:

- Select current branch 'current'
- `New branch from 'current'` 

_4.4m views_

## [How do I undo 'git add' before commit?](https://stackoverflow.com/questions/348170/how-do-i-undo-git-add-before-commit)

Commit view:

- Unselect files

_4.5m views_


## [How do I force "git pull" to overwrite local files?](https://stackoverflow.com/questions/1125968/how-do-i-force-git-pull-to-overwrite-local-files)
- Commit view
	- Select all files.
	- Commit with message **WIP**
- Branch view
	- Fetch (top-right corner)
	- `New branch` with name **my-branch-old**
	- Select branch **my-branch** 
	- `Delete`
	- Select branch **origin/my-branch**
	- `Checkout`

_6.9m views_


## [How do I check out a remote Git branch?](https://stackoverflow.com/questions/1783405/how-do-i-check-out-a-remote-git-branch)

Branch view:

- Select `some-remote/some-branch
- `Checkout`

_7.1m views_


## [How to remove local (untracked) files from the current Git working tree](https://stackoverflow.com/questions/61212/how-to-remove-local-untracked-files-from-the-current-git-working-tree)

Commit view:

- Select untracked files
- `Delete`

_3.1m views_


## [How to modify existing, unpushed commit messages?](https://stackoverflow.com/questions/179123/how-to-modify-existing-unpushed-commit-messages)

Git view:

- Select commit
- `Edit commit message`

_3.1m views_


## [How do I revert a Git repository to a previous commit?](https://stackoverflow.com/questions/4114095/how-do-i-revert-a-git-repository-to-a-previous-commit)

Git view:

- Select commit
- `New branch` or
- `Reset current branch to here`
	- select either `Soft`, `Hard`, `Mixed`, `Keep`

_8.7m views_


## [How do I make Git forget about a file that was tracked, but is now in .gitignore?](https://stackoverflow.com/questions/1274057/how-do-i-make-git-forget-about-a-file-that-was-tracked-but-is-now-in-gitignore)

Ok this one is nasty and don't have a clear answer answer either in StackOverflow nor in my IDEA. It is also rare. Googling probably the best solution here.

_1.9m views_

## [Move the most recent commit(s) to a new branch with Git](https://stackoverflow.com/questions/1628563/move-the-most-recent-commits-to-a-new-branch-with-git)

> From `master A - B - C - D - E`
> To      `master A - B`
>          `newbranch   \ C - D - E`

- Branch view
	- `New branch` 
	- with name **newbranch**
	- uncheck `Checkout branch`
	- You are still on master
- Git view
	- Select commit **B**
	- `Reset branch to here`
	- `HARD`

_1.5m views_


## [How do I discard unstaged changes in Git?](https://stackoverflow.com/questions/52704/how-do-i-discard-unstaged-changes-in-git)

Commit view:

- Select files
- `Rollback`

_3.0m views_

## [How to change the URI (URL) for a remote Git repository?](https://stackoverflow.com/questions/2432764/how-to-change-the-uri-url-for-a-remote-git-repository)

- `Find Action` > `Manage Remotes`

_3.0m views_

## [How do I reset or revert a file to a specific revision?](https://stackoverflow.com/questions/215718/how-do-i-reset-or-revert-a-file-to-a-specific-revision)

`Find Action` > `Compare with Branch`

_2.6m views_

## [How do I push a new local branch to a remote Git repository and track it too?](https://stackoverflow.com/questions/2765421/how-do-i-push-a-new-local-branch-to-a-remote-git-repository-and-track-it-too)

`Find Action` > `Push`

_4.9m views_

## [How do I resolve merge conflicts in a Git repository?](https://stackoverflow.com/questions/161813/how-do-i-resolve-merge-conflicts-in-a-git-repository)

`Find Action` > `Resolve Conflicts`

_3.2m views_

## [How do I add an empty directory to a Git repository?](https://stackoverflow.com/questions/115983/how-do-i-add-an-empty-directory-to-a-git-repository)

Same as in the command line, you commit an empty file

`my-directory/.gitempty

_1.3m views_

## [How to determine the URL that a local Git repository was originally cloned from](https://stackoverflow.com/questions/4089430/how-to-determine-the-url-that-a-local-git-repository-was-originally-cloned-from)

 `Find Action` > `Manage Remotes`

_3.8m views_

## [How do I squash my last N commits together?](https://stackoverflow.com/questions/5189560/how-do-i-squash-my-last-n-commits-together)

Git view:

- Select commits
- `Squash commits`

_2.8m views_

## [Undo a Git merge that hasn't been pushed yet](https://stackoverflow.com/questions/2389361/undo-a-git-merge-that-hasnt-been-pushed-yet)

Git view:

- Select commit before the merge
- `Reset current branch to here...`
- `Hard` 

_2.9m views_

## https://stackoverflow.com/questions/7244321/how-do-i-update-or-sync-a-forked-repository-on-github

- `Find Action` > `Manage Remotes`
	- Add the upstream URL if necessary
- `Find Action` > `Fetch`
- Git View
	- Select branch `upstreamm/master`
	- `Reset current branch to here...`
	- `Soft` (keep all your local changes)
- Git View
	- Do one or more commits
	
_1.1m views_

## [How do I remove a submodule?](https://stackoverflow.com/questions/1260748/how-do-i-remove-a-submodule)

Real answer is to never use git submodules

_1.2m view_

## [How do I "git clone" a repo, including its submodules?](https://stackoverflow.com/questions/3796927/how-do-i-git-clone-a-repo-including-its-submodules)

Real answer is to never use git submodules

_1.3m view_

## [Make an existing Git branch track a remote branch?](https://stackoverflow.com/questions/520650/make-an-existing-git-branch-track-a-remote-branch)

- `Find Action` > `Push`
- Enter name of the branch you want to track

_1.6m views_

## [How do I delete a remote tag?](https://stackoverflow.com/questions/5480258/how-do-i-delete-a-remote-tag)

Git view

- Find commit with the tag **my-tag**
- `Tag 'my-tag' ...`
- `Delete`
- `Delete on remote`

_1.6m views_

## [How to view the change history of a file using Git?](https://stackoverflow.com/questions/278192/view-the-change-history-of-a-file-using-git-versioning)

`Find Action` > `Show History>

_2.1m views_

## [How do I stash only one file out of multiple files that have changed?](https://stackoverflow.com/questions/3040833/how-do-i-stash-only-one-file-out-of-multiple-files-that-have-changed)

`Find Action` > `Shelve Changes` 

_1.1m views_


## [How do I get the current branch name in Git?](https://stackoverflow.com/questions/6245570/how-do-i-get-the-current-branch-name-in-git)

It's in the IDE in the bottom-right corner.

 _2.5m views_ 
 
 Geez, so much for this one? 
 WTF git?

## [How do I get the hash for the current commit in Git?](https://stackoverflow.com/questions/949314/how-do-i-get-the-hash-for-the-current-commit-in-git)

Git view

- Select commit
- `Copy reviesion number`

Geez that's also a simple one.

_1.2m views_

## [How do I remove a directory from a Git repository?](https://stackoverflow.com/questions/6313126/how-do-i-remove-a-directory-from-a-git-repository)

Delete repository and commit.

_1.7m views_ !!

## [How do I untrack a file from a Git repository?](https://stackoverflow.com/questions/2047465/how-do-i-delete-a-file-from-a-git-repository)

That one is not in IDEA but [you can implement an External tool](https://youtrack.jetbrains.com/issue/IDEA-107359/Ability-to-remove-files-from-version-control#focus=Comments-27-4262410.0-0).

_3.0m views_

## [How do I fix a Git detached head?](https://stackoverflow.com/questions/10228760/how-do-i-fix-a-git-detached-head)

Branches view

- `New branch`

_2.1m views_

## [How to get just one file from another branch?](https://stackoverflow.com/questions/2364147/how-to-get-just-one-file-from-another-branch)

`Find Action` > `Compare With Branch`

_1.1m views_

## [Why do I need to do `--set-upstream` all the time?](https://stackoverflow.com/questions/6089294/why-do-i-need-to-do-set-upstream-all-the-time)

You don't in IntelliJ

_1.2m views_

## [What to do when git push requires username and password?](https://stackoverflow.com/questions/6565357/git-push-requires-username-and-password)
Usually I need to [switch remote URLs from HTTPs to SSH](https://docs.github.com/en/get-started/getting-started-with-git/managing-remote-repositories#switching-remote-urls-from-https-to-ssh)

`Find Action` > `Manage Remotes`

_1.7m views_

## [How to remove remote origin from a Git repository](https://stackoverflow.com/questions/16330404/how-to-remove-remote-origin-from-a-git-repository)

`Find Action` > `Manage Remotes`

_1.1m views_

## [How to reword/reorder/merge/squash multiple commits?](https://stackoverflow.com/questions/1186535/how-do-i-modify-a-specific-commit)

Git view

- Select last relevant commit
- `Interactively rebase from Here`

_I actually did'nt know that one, it's very nice!_
<img width="1235" alt="Rebasing_Commits_et_plugins_–___IdeaProjects_refreshVersions_patou" src="https://user-images.githubusercontent.com/459464/182011123-6599ee84-ba6f-41c7-b524-ec44ac83c1e3.png">

__1.2m views


