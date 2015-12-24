>#### The tl;dr

>- Include files you forgot to add: `git add newfile && git commit --amend -no-edit`

####Amending Commits

Including files you forgot to add to the previous commit:

- `git add newfile`
- `git commit --amend --no-edit`

This will take the currently-staged changes and incorporate them into the previous commit, reusing the existing commit message thanks to the --no-edit flag.



