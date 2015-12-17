
### Resources

- Interactive Tutorial covering a walk through of forks and pull requests: http://jlord.us/git-it/
- MakerSquare's resource: http://bookstrap.makersquare.com/curriculum/git-workflow-overview

### Checklist

- [ ] Did I create my work branch off of master (didn't cut new branches from existing feature branches)?
- [ ] Did I follow the correct naming convention for my branch?
- [ ] Is my branch focused on a single main change?
- [ ] Do all of my changes directly relate to this change?
- [ ] Did I rebase the upstream master branch after I finished all my
  work?
- [ ] Did I write a clear pull request message detailing what changes I made?
- [ ] Did I get a code review?
- [ ] Did I make any requested changes from that code review?

General Workflow
-----------------

#### Checking the state of your code

1. `git status` will tell you if your changes are staged, unstaged, or a clean slate.
2. `git branch -a` will tell you what branch you are currently on.

#### Initial Setup

```
$ git clone https://github.com/polinadotio/trendr.git
$ cd
$ git remote add upstream https://github.com/mks-greenfield/trendr.git
$ git branch -a
```

1. Fork the repo.
1. Clone from the forked version on your Github account to your local machine. `git clone https://github.com/<USER-NAME>/<REPO_NAME>.git`
1. Add a remote pointing to the **original** (upstream) repository. `git remote add upstream https://github.com/<REPOSITORY_NAME>/repository.git`

#### Writing and Committing Features

```
$ git checkout -b feat-branch origin/development
Branch development set up to track remote branch development from origin.
Switched to a new branch 'feat-branch'
$ git branch -a
$ git pull --rebase upstream development
From https://github.com/mks-greenfield/trendr
 * branch            development -> FETCH_HEAD
Already up-to-date.
$ git add -A
$ git status
$ git commit -m "[feat] Add feature"
$ git pull --rebase upstream development
$ git push origin feat-branch
```

1. Create a feature branch from master. `git checkout -b [name_of_your_new_branch]`
  - Prefix your branch name with what you are working on:
      - Example: `feat-authentication`
      - bug-...
      - feat-...
      - test-...
      - doc-...
      - refactor-...
  - View all branches: `git branch -a`
  - To create a branch off a remote branch that is not master: `git checkout -b [name_of_your_new_branch] origin/[name of remote branch]`
1. Commit every time you implement a working piece of your program. Try not to add 10 lines of code in 1 file and 20 lines in another unrelated file before committing once.
1. To stage files to commit, you can cover your bases by using `git add -A`. However you can use any of the following:
  - `git add -A`: Stage all (new, modified, deleted) files.
  - `git add .`: Stage new and modified files only.
  - `git add -u`: Stage modified and deleted files only.
  - `git add [filename]`: Stage specific file.
1. Use `git status` to verify that you've staged all files you wanted to change.
1. `git commit` to add changes.

#### Merging a Feature Branch and opening a Pull Request

1. Pull updated code from the original source repo into your local clone by running `git pull --rebase upstream master`.
1. Push your feature branch to a branch on **your** forked Repository on Github: `git push origin <branch-name>`. 





