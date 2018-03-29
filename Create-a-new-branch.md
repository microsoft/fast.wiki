
1. Create a unique branch name tracking `origin/master`
```bash
$ git checkout -b <users/alias/feature-branch-name> origin/master
```
2. Use git status to verify the current branch and modified files.
```bash
$ git status
```

## Add changed files to index
Use git add to prepare your work for committing
```bash
$ git add --all 
```
or
```bash
$ git add .
```

## Recommended best practices
* Use all lower cased hyphen-delimited branch names for readability
* Format as <users/alias/branch-name>. For example, users/jdoe/task-issue-title
* Create as new branch for each work issue using the `-b` argument.
* Always track `origin/master`
* Commit messages should use lowercase imperative present tense. In other words, use commands. Instead of “I added tests for ...” use “add tests for ...”