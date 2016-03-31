上記 commit を上げるまでにしたこと

1、 git merge
```
[vagrant@www sandbox]$ git merge master
Auto-merging hoge.html
CONFLICT (add/add): Merge conflict in hoge.html
Auto-merging index.html
Automatic merge failed; fix conflicts and then commit the result.
```

2、 git status
```
[vagrant@www sandbox]$ git status
# On branch test
# Changes to be committed:
#
#       modified:   index.html
#
# Unmerged paths:
#   (use "git add/rm <file>..." as appropriate to mark resolution)
#
#       both added:         hoge.html
```
hoge.html が conflict しています。
conflict した内容と、していない部分を分けて commit するために、
hoge.html を git reset します。（これしないと、index.html が commit 出来ないからです）

ちなみにここで git commit すると、 add しろっていうエラーになります。
```
[vagrant@www sandbox]$ git commit 
U       hoge.html
fatal: 'commit' is not possible because you have unmerged files.
Please, fix them up in the work tree, and then use 'git add/rm <file>' as
appropriate to mark resolution and make a commit, or use 'git commit -a'.
```

3、conflict したソースを git reset
```
[vagrant@www sandbox]$ git reset hoge.html
Unstaged changes after reset:
M       hoge.html
```
結果
```
[vagrant@www sandbox]$ git status
# On branch test
# Changes to be committed:
#
#       modified:   index.html
#
# Changed but not updated:
#   (use "git add <file>..." to update what will be committed)
#   (use "git checkout -- <file>..." to discard changes in working directory)
#
#       modified:   hoge.html
#
```
Unmerged paths が Changed but not updated になります。

4、 conflict していないソースをcommit します。
```
[vagrant@www sandbox]$ git commit

Merge branch 'master' into test

Conflicts:
        hoge.html
#
# It looks like you may be committing a MERGE.
# If this is not correct, please remove the file
#       .git/MERGE_HEAD
# and try again.
#
```
