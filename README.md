<h2>建立 github 專案後利用 git 同步地端檔案回雲端 github</h2>

    1. git init # 初始化地端 git 倉庫
    2. git add README.md # 把需要追蹤的檔案加入 git tracking tree
    3. git commit -m "first commit" # 提交程式會建立節點
    4. git branch -M main # 建立分支使用 (有需要再用)
    5. git remote add origin https://github.com/YUPI-0/AI_WEB.git  # origin 表示 https://github.com/YUPI-0/AI_WEB.git
    6. git remote -v # 查目前雲端倉庫有哪些
    7. git push -u origin main # 將地端檔案同步回雲端 github

<h2>將 github 專案抓回地端 </h2>

    # 先下載 git, 用 git bash 黑畫面 
    git clone https://github.com/YUPI-0/AI_WEB.git


<h2>程式碼更動後 git push 回雲端 github </h2>

    1. git status # 查看那些檔案更動或新增尚未追蹤
    2. git add new_files.xx # 將新增尚未追蹤的檔案加入 tracking tree (不一定有)
    3. git add -u # 如果更動的檔案都是本來就存在 tracking tree 中的可以直接用這個全部更新
    4. git commit -m "這次做了甚麼變動"
    5. git push origin main

<h2>其他指令</h2>
git status # 查看變動了甚麼
git diff filename.xx # 具體看檔案內修改了啥
git log --oneline # 查看提交狀況