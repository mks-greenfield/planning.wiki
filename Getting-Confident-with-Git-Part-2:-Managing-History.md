>#### The tl;dr

>- Use a custom command line prompt to show your current Git branch and changes.
- Always commit all the time!
- `git stash -u` is your panic button. Stash your changes if you're not ready to commit.
- `reflog` is Git's internal record log. Try it out, it's pretty cool.
- The default `git log` isn't super helpful: make it better with an alias! (see below)

### Managing Git History

####Search Logs by Commit Message

```
$ git log -g --grep="server"
commit 22626e9acec87a1662da4211cd0f7501243c864c
Reflog: HEAD@{26} (Polina Soshnin <psoshnin@wellesley.edu>)
Reflog message: pull: Fast-forward
Author: Polina Soshnin <psoshnin@wellesley.edu>
Date:   Thu Dec 17 11:57:43 2015 -0800

    Merge pull request #3 from kcvan/feat-server
    
    [feat] Add basic server and package.json
```

####File Specific Git Log

In some cases, you may want to see the changes to a single file to understand that file's specific history.

```
$ git log --oneline -- package.json
7995bff [fix] Remove merge conflict annotations
102486c [fix] Remove merge conflicts
b848409 [refactor] Refactor to pull data from mongodb
37897ff [feat] Add jshint to Gruntfile and fix syntax errors
7dbfa4d [refactor] Edit package.json
```

Use the `git blame` command to see the most recent commit that modified a given line, for every line in the file.

```
$ git blame package.json 
0b603dc0 (kcvan          2015-12-17 11:13:48 -0800  1) {
0b603dc0 (kcvan          2015-12-17 11:13:48 -0800  2)   "name": "trendr",
0b603dc0 (kcvan          2015-12-17 11:13:48 -0800  3)   "version": "1.0.0",
3e541547 (Polina Soshnin 2015-12-18 14:51:07 -0800  4)   "description": "Trendr",
7dbfa4de (Polina Soshnin 2015-12-18 15:49:40 -0800  5)   "main": "server.js",
0b603dc0 (kcvan          2015-12-17 11:13:48 -0800  6)   "scripts": {
3e541547 (Polina Soshnin 2015-12-18 14:51:07 -0800  7)     "start": "nf start",
b6745686 (Polina Soshnin 2015-12-17 13:45:47 -0800  8)     "test": "echo \"Error: no test specified\" && exit 1",
b6745686 (Polina Soshnin 2015-12-17 13:45:47 -0800  9)     "postinstall": "./node_modules/bower/bin/bower install"
0b603dc0 (kcvan          2015-12-17 11:13:48 -0800 10)   },
```

#### Git Show

`git log` and `git blame` help us track down commits. Use the `git show` command to display the commit info and a diff of the changes the commit introduced.

```
$ git show 0b603dc0
commit 0b603dc0c55374d26b72e3dbadf8d27231ec6297
Author: kcvan <kcongvan@gmail.com>
Date:   Thu Dec 17 11:13:48 2015 -0800

    [doc] Add package.json file with dependencies

diff --git a/package.json b/package.json
```

