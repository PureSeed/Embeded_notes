## 前置知识
**GitHub链接：** github.com/ 用户名/仓库名
**Code：** 下载压缩包，解压出来就是那一堆文件，没有安装包，这只是源代码
**Releases:** 作者把做好的成品，打包放在这里
**Assets：**  打包好的安装包
**README：** 使用说明
**Issues：** 给作者报的问题、解决方案

## 版本管理
![[Pasted image 20261222163829.png|900]]
当一个文件夹被Git管理起来之后，就变成了一个Git仓库。别Git管理的文件夹下面会生成一个 `.git` 的子文件夹，用来存放Git的版本信息
Git用commit（提交）作为版本控制的基本单元，每完成一个commit，Git都保存了一个仓库，这样整条链路都是可回溯，可查看历史的
Local Repository 本地仓库
Remote Repository 远端仓库：如GitHub、Gitlab等
`.gitignore` 不想存档的文件的名单

**Github CLI：让AI操作Github**
![[Pasted image 20261222162319.png|700]]

----
## 分支管理
想试一个新功能，又希望主线保持稳定时，可以从主分支开一条新分支，在上面修改和提交。
功能完成并确认效果后，可以让 Agent 把功能分支合并到本地的主分支。


## Worktree 工作树
想让多个 Agent 同时处理不同任务时，先给每个任务准备独立的 worktree 和分支，worktree是隔离电脑的文件夹，使得你可以用不用AI或对话，同时进行不同的任务。
接下来，分别用 Agent 打开对应的文件夹，安排各自的任务。
![[Pasted image 20261222181110.png]]

----
## 四、用 Issue 和 PR 协作
**操作顺序：** 记录任务 → 对齐方案 → 开分支修改 → 提 PR → 审核和合并。
PR可以理解为合并申请单，
![[Pasted image 20261222181243.png]]
