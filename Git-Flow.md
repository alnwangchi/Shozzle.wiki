## **Git Flow**

---
### Prerequisite

切到dev分支 `git checkout dev`

---
### Before Develop

**1. 更新dev `git pull`** <br>
**2. 切到新分支 `git checkout -b {分支名}`** <br>

### During Develop (**loop after every changed**)

**3. stage起來 `git add .`** <br>
**4. commit起來 `git commit -m "{commit名字}"`** <br>

### After Develop

**5. 切回dev `git checkout dev`** <br>
**6. 更新dev `git pull`** <br>
**7. 切回原來的分支 `git checkout -`**
**8. rebase `git rebase dev`**
**9. push到remote `git push -u origin {遠端分支名}`**

### Resolve Conflict

**10. 先重複5~8的步驟 `git checkout dev;git pull;git checkout -;git rebase dev`**
**11. 遇到衝突，到vscode解決衝突**
**12. 解決完衝突後 `git rebase --continue`**
**13. 進到vim後下 `:wq`，然後按`Enter`**
**14. 再push到remote `git push -f`**

