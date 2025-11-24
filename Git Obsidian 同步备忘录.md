
这份备忘录总结了使用 Git/GitHub 同步 Obsidian 文档库时最常见的错误和解决方法。

### 一、基础设置：初始化和连接远程仓库

**目标：** 让本地文件夹（Vault）与 GitHub 仓库建立首次连接。

|**步骤**|**目的**|**命令**|**常见问题及解决**|
|---|---|---|---|
|**1. 初始化仓库**|在当前文件夹创建 `.git` 文件夹，开始跟踪文件。|`git init`|**提示：** 本地分支名默认为 `master`。|
|**2. 添加远程地址**|告诉本地 Git 仓库，远程的 GitHub 地址在哪里。|`git remote add origin <HTTPS 地址>`|**提示：** `origin` 是远程仓库的惯用名称。|
|**3. 跟踪所有文件**|将工作目录中的所有文件添加到暂存区。|`git add .`|🚨 **如果忘记**，文件将不会被提交！|
|**4. 创建版本记录**|将暂存区的文件打包成一个历史版本。|`git commit -m "Initial commit"`|**提示：** 首次提交可能提示设置 `user.email` 和 `user.name`。|

---

### 二、首次推送：分支冲突与鉴权失败

这是最容易出错的阶段。

#### ❌ 错误 1: 鉴权失败 (`鉴权失败`)

**现象：** 终端提示输入 `Password`，但输入账户密码后提示 `Password authentication is not supported`。

**原因：** GitHub 不再支持使用密码进行命令行 Git 操作，必须使用 PAT。

**✅ 解决办法：使用 PAT 令牌**

1. 登录 GitHub -> Settings -> Developer settings -> Personal access tokens (Classic)。
2. 生成一个新 Token，**权限 (Scope) 必须勾选 `repo`**。
3. 复制生成的长字符串。
4. 在终端提示输入 `Password` 时，**粘贴**这个 Token。
    

#### ❌ 错误 2: 分支冲突 (`non-fast-forward`)

**现象：** 提示 `无法推送一些引用`，因为你的本地提交落后于远程分支（通常是 GitHub 自动创建了 README 或 License 文件）。

**原因：** 远程仓库比本地多了一个提交记录。

**✅ 解决办法：先拉取，后推送**

|**步骤**|**目的**|**命令**|
|---|---|---|
|**1. 分支重命名**|统一本地分支名（`master`）为远程标准（`main`）。|`git branch -M main`|
|**2. 强制合并拉取**|下载远程更改并与本地更改合并，允许合并不相关的历史。|`git pull origin main --allow-unrelated-histories`|
|**3. 最终推送**|将合并后的本地完整版本推送到 GitHub。|`git push -u origin main`|

---

### 三、维护与修正：日常操作与贡献者修改

#### 🔁 日常同步流程

这是你安装了 Obsidian Git 插件后，它在后台执行的操作。

1. 拉取最新更改（同步其他设备的更新）：
    
    git pull
    
2. 暂存所有文件（将 Obsidian 中的新更改加入跟踪）：
    
    git add .
    
3. 提交新版本（创建一个新的历史记录）：
    
    git commit -m "Daily notes sync"
    
4. 推送至 GitHub（将本地版本发送到远程）：
    
    git push
    

#### 👤 修正错误的贡献者身份

如果你因为用户名或邮箱打错，导致贡献者列表出现多个身份，需要重写历史记录：

|**步骤**|**目的**|**命令**|
|---|---|---|
|**1. 设置正确的身份**|确保未来和修正后的提交都使用正确的身份。|`git config --global user.name "Your Name"`<br><br>  <br><br>`git config --global user.email "your@verified.email"`|
|**2. 修正上一次提交**|将上一次的提交作者信息修正为新的身份。|`git commit --amend --no-edit --reset-author`|
|**3. 强制覆盖历史**|因为你修改了历史，必须强制推送覆盖远程旧记录。|`git push --force-with-lease origin main`|