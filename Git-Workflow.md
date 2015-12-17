
### Resources

- Interactive Tutorial covering a walk through of forks and pull requests: http://jlord.us/git-it/
- MakerSquare's resource: http://bookstrap.makersquare.com/curriculum/git-workflow-overview

### General Workflow

#### Initial Setup

1. Fork the repo.
1. Clone from the forked version on your Github account to your local machine. `git clone https://github.com/<USER-NAME>/<REPO_NAME>.git`
1. Add a remote pointing to the **original** (upstream) repository. `git remote add upstream https://github.com/<REPOSITORY_NAME>/repository.git`

#### Writing Features

1. Create a feature branch from master. `git checkout -b [name_of_your_new_branch]`
  - View all branches: `git branch -a`
  - To create a branch off a remote branch that is not master: `git checkout -b [name_of_your_new_branch] origin/[name of remote branch]`





