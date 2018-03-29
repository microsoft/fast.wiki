
1. Use `git add --all` or `git add .` to prepare your work for committing
2. When saving work that is in progress, it's best practice to actively commit to your feature branch when it feels best to "save" your work. These commits should be squashed or amended before the final Pull Request is submitted.
```bash
$ git commit -m "wip"
```
2. As you continue adding work in progress to the feature branch, instead of adding another commit, you can amend the previous commit. Amending the commit will prompt you (via VIM) to update the commit message of the previous commit if so desired. If there is no need to update the commit message, just quit out of VIM.
```bash
$ git commit --amend
$ :q
```
3. When you're done working and wish to make a commit maintained in the Git history, use the same --amend process to update the "wip" message to a proper commit message. 
  a. `i` to put you into VIM's interactive mode for editing your comment
  b. `esc` to exit interactive mode
  c. `:wq` to write to the document and quit VIM