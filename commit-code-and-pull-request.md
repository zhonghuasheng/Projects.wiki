前提：负责人创建仓库，我被负责人邀请进入开发小组

# 1、将远程仓库clone到本地

git clone 仓库地址

例如：git clone https://github.com/zhonghuasheng/musicstore-jsp.git

# 2、在GitHub上创建新分支

分支命名为ms-119，前缀ms是项目musicstore的缩写，后缀119是bug的issue ID

进入远程仓库，选择分支develop，然后在输入框输入ms-119，回车即可

![](https://github.com/zhonghuasheng/musicstore-jsp/blob/develop/document/wiki/commit%20code%20and%20pull%20request/2.png)

# 3、本地仓库和远程仓库保持同步

git pull --all

![](https://github.com/zhonghuasheng/musicstore-jsp/blob/develop/document/wiki/commit%20code%20and%20pull%20request/3.png)

# 4、向本地仓库分支提交代码

将更改后的代码复制到相应位置，切换到2创建的新分支ms-119上，提交代码，用到的git命令

切换分支：git checkout ms-119

将文件添加到本地仓库：

git add . //提交所有文件

git add src //仅提交src文件夹以及其目录下的所有文件

提交代码：git commit -m "注释内容"

修补bug注释内容格式：fix(模块): 中文注释 #issue id

例如：git commit -m "fix(register): 修复用户注册时不选择出生日期字段报错500 #119"

![](https://github.com/zhonghuasheng/musicstore-jsp/blob/develop/document/wiki/commit%20code%20and%20pull%20request/4.png)

# 5、修改最近一次提交的注释

我提交的注释存在一些问题，需要修改，没问题可跳过这一步

修改最近一次的commit message的两种方法

方法1：git commit -m --amend "注释内容"，更方便，推荐使用

例如：git commit -m --amend "fix(register): 修复用户注册时不选择出生日期字段报错500 #119"

方法2：

git commit --amend，回车，英文状态下按下字母i，进入编辑状态，改好后同时按住Esc和:(英文冒号)，输入wq!，回车，保存并退出

![](https://github.com/zhonghuasheng/musicstore-jsp/blob/develop/document/wiki/commit%20code%20and%20pull%20request/5.png)

# 6、把develop分支的最新代码拉到本地

develop的最新代码有可能比本地新，有可能会有冲突需要解决

git fetch origin develop:develop

这一步操作完之后看下状态：git status

# 7、和develop分支rebase

git rebase origin/develop

rebase之后看下状态：git status

# 8、向远程仓库推送代码

没有冲突，可以向远程仓库推送代码：git push origin ms-119

![](https://github.com/zhonghuasheng/musicstore-jsp/blob/develop/document/wiki/commit%20code%20and%20pull%20request/8-1.png)

这时打开GitHub就可以看到推送提示了

![](https://github.com/zhonghuasheng/musicstore-jsp/blob/develop/document/wiki/commit%20code%20and%20pull%20request/8-2.png)

# 9、拉取请求，将代码提交到develop分支上

在GitHub页面，点击New pull request

![](https://github.com/zhonghuasheng/musicstore-jsp/blob/develop/document/wiki/commit%20code%20and%20pull%20request/9-1.png)

描述相关信息，注释内容会自动填充到标题框，注意选择代码评审人，分配人，标签和项目。注意提交分支，是从自己创建的分支ms-119向develop分支提交，点击Create pull request

![](https://github.com/zhonghuasheng/musicstore-jsp/blob/develop/document/wiki/commit%20code%20and%20pull%20request/9-2.png)

# 10、再次提交

我在修改了提交代码中存在的问题之后，又按照上述步骤提交了一遍

![](https://github.com/zhonghuasheng/musicstore-jsp/blob/develop/document/wiki/commit%20code%20and%20pull%20request/10.png)

# 11、分支ms-119的去向

当分支ms-119代码被合并(merge)之后，分支ms-119也就完成了它的使命，此时要把该分支从仓库中移除，因为随着开发的进度，分支会越来越多，不便管理

查看所有分支列表：git branch -a

红色字体部分是远程仓库所有分支

白色字体部分是本地仓库所有分支

![](https://github.com/zhonghuasheng/musicstore-jsp/blob/develop/document/wiki/commit%20code%20and%20pull%20request/11-1.png)

删除远程分支：git push origin --delete 分支名

![](https://github.com/zhonghuasheng/musicstore-jsp/blob/develop/document/wiki/commit%20code%20and%20pull%20request/11-2.png)

删除本地分支：git branch -d 分支名

![](https://github.com/zhonghuasheng/musicstore-jsp/blob/develop/document/wiki/commit%20code%20and%20pull%20request/12-3.png)

查看本地所有分支列表：git branch

![](https://github.com/zhonghuasheng/musicstore-jsp/blob/develop/document/wiki/commit%20code%20and%20pull%20request/12-4.png)

![](https://github.com/zhonghuasheng/musicstore-jsp/blob/develop/document/wiki/commit%20code%20and%20pull%20request/12-5.png)