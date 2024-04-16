* rename branch: git branch -m old-name new-name
* Hủy commit nhưng vẫn giữ lại code: git reset --soft HEAD~numbercommit/commitId
* Hủy commit nhưng không giữ lại code: git reset --hard HEAD~numbercommit/commitId
* Hủy file đã add : git reset HEAD <file>
* revert lại commit cuối cùng : git reset --hard origin/branchname 
* kiểm tra sự thay đổi của branch: git diff --stat branchname
* add file change vào commit cuối cùng : git commit --amend => git push origin branchname -f
* rebase all commit in branch : git rebase -i HEAD~~ => giữ lại 1 pick và chuyển hết các commit khác thành squash
* delete branch: git branch -d brandname
* push -f : git push -f origin brandname
* git reset file unmerged: 

        - git reset first_Name.txt
        - git checkout first_Name.txt

