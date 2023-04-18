### Git Flow Diagram

<img src="https://i.imgur.com/xWxvh4f.png" title="source: imgur.com" />

### Prerequisite

切到dev分支 `git checkout dev`

---
### 🚀 Before Develop

**1. 更新dev `git pull`** <br>
**2. 切到新分支 `git checkout -b {分支名}`** <br>

### 🚀 During Develop (**loop after every changed**)

**3. stage起來 `git add .`** <br>
**4. commit起來 `git commit -m "{commit名字}"`** <br>

### 🚀 After Develop

**5. 切回dev `git checkout dev`** <br>
**6. 更新dev `git pull`** <br>
**7. 切回原來的分支 `git checkout -`** <br>
**8. rebase `git rebase dev`** <br>
**9. push到remote `git push -u origin {遠端分支名}`** <br>

### 🚀 Resolve Conflict

**10. 先重複5~8的步驟 `git checkout dev;git pull;git checkout -;git rebase dev`** <br>
**11. 遇到衝突，到vscode解決衝突** <br>
**12. 解決完衝突後 `git rebase --continue`** <br>
**13. 進到vim後下 `:wq`，然後按`Enter`** <br>
**14. 再push到remote `git push -f`** <br>

---
> ### Git 超快速作弊法

找到root的`.gitconfig`檔案，然後在檔案最後面加上下面指令:
```
[alias]
    ck = checkout
    ci = commit
    br = branch
    st = status
    rb = rebase
    pd = !git checkout dev && git pull && git checkout -
```
這樣以後就不用打勒勒長的指令了 (ex: 如果要切換分支就可以打`git ck {分支名}`)