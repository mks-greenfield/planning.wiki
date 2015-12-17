
### Resources

- Interactive Tutorial covering a walk through of forks and pull requests: http://jlord.us/git-it/
- MakerSquare's resource: http://bookstrap.makersquare.com/curriculum/git-workflow-overview

### General Workflow

#### Checking the state of your code

1. `git status` will tell you if your changes are staged, unstaged, or a clean slate.
2. `git branch -a` will tell you what branch you are currently on.

#### Initial Setup

1. Fork the repo.
1. Clone from the forked version on your Github account to your local machine. `git clone https://github.com/<USER-NAME>/<REPO_NAME>.git`
1. Add a remote pointing to the **original** (upstream) repository. `git remote add upstream https://github.com/<REPOSITORY_NAME>/repository.git`

#### Writing Features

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
1. To stage files to commit, use one of the following:
  - Add everything in current path: `git add .`
  - Adds only a specific file: `git add [filename]`
 




