>#### The tl;dr

>- Amend a commit: `git commit --amend`
- Include files you forgot to add: `git add newfile && git commit --amend -no-edit`

####Amending Commits

`git commit --amend`

This will open your editor with the commit message already populated. You can now edit as needed, and quit and save when ready. Git will then create a new commit that reuses the code from the previous version of our commit, but containing our updated commit message.

Including files you forgot to add to the previous commit:

- `git add newfile`
- `git commit --amend --no-edit`

This will take the currently-staged changes and incorporate them into the previous commit, reusing the existing commit message thanks to the `--no-edit` flag.






