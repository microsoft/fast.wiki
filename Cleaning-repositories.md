Remote and local branches should be maintained and kept clean. Here are some common usages and commands.

View local branches
```bash
$ git branch
```
View all branches including remotes
```bash
$ git branch -a
```
View only remote branches
```bash
$ git branch –r
```
View only YOUR remote branches
```bash
$ git branch –r | grep v-[alias]
```
View local branches that are merged into Master
```bash
$ git branch --merged
```
View remote branches merged Master
```bash
$ git branch --remotes --merged
```
View local branches NOT merged into Master
```bash
$ git branch --no-merged
```
View remote branches NOT merged Master
```bash
$ git branch --remotes --no-merged
```
Delete a remote branch
```bash
$ git push origin --delete <feature branch>
```
Delete a local branch
```bash
$ git branch –D <feature branch>
```