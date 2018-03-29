In the process of doing work, and while preparing code review, sometimes you have to resolve conflicts locally.
	
* **NEVER** pull master into your branch
* **NEVER** `--force` push on master or GitHub

1. Switch to master branch
```bash
$ git checkout master
```
2. Pull down the latest source code
```bash
$ git pull
```
3. Switch to your feature branch
```bash
$ git checkout <feature-branch-name>
```
4. Rebase your feature branch onto master
```bash
$ git rebase master
```
5. If conflicts, fix them and continue
```bash
$ git add .
$ git rebase --continue
```
6. Push your rebased changes to GitHub
```bash
$ git push origin <feature branch> --force
```

`--force` should only be used on the first push to GitHub. 
More info: [Rebasing vs Merging](https://www.atlassian.com/git/tutorials/merging-vs-rebasing)