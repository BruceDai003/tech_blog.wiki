# 我在windows的换行符和linux不一样了啊
---
[github doc设置参考](https://docs.github.com/en/github/using-git/configuring-git-to-handle-line-endings#platform-all)

# format-patch
---
将多个commit合并成一个patch打包出来，需要加上--stdout
另外，注意范围的第一个commit是不被包含在内的，所以这里使用了`^`取前一个。
```
git format-patch -k 05787e5c2e^..5952ff44d1 --stdout > amp.patch
```

# track a remote branch
---
1. 已有的remote branch，创建一个本地分支来跟踪
```
git checkout --track origin/dev
```
2. 有了本地的branch，发布到一个新的remote branch
```
git push -u origin dev
```
3. 之后才发现，没有设定对应的remote branch，也可以添加
```
git branch -u origin/dev
```

# cherry-pick
用法很简单，但是一般什么时候用呢？
1. 团队合作：比如后端和前端都需要用到一个数据结构。前端看到后端在某个分支的commit创建了该数据结构，可以直接cherry-pick过来，继续在自己的分支工作。
2. 热修复：当前工作分支正在开发一个新的功能，但是发现了之前的一个bug，提交了commit。那么也可以把该commit给cherry-pick到master。
3. 撤销修改或者恢复丢失的commit:比如某些branch已经过时了，或者PR没有被合并到master。但是其中有用的commit仍然可以被cherry-pick到主分支。

How to use?
比如分支长这样：
a - b - c - d   Main
         \
           e - f - g Feature
现在要把Feature分支的f这个commit给合并到Main。
```
git checkout main
git cherry-pick f
```
就变成这样了：
    a - b - c - d - f   Main
         \
           e - f - g Feature

一些其他可选项：
`-edit`: 会提示输入commit message，然后才apply。

`--no-commit`: 不用直接生成一个commit，而是将picked commit加入到working directory里。

# Delete branches
---
只保留master
git branch | grep -v "master" | xargs git branch -D 

# git push says Everything-up-to-date
其实是因为你本地有一个分支（不是当前的分支）和你要push的远端分支是对应的（比如同名或--set-upstream过）。此时会去尝试将那个同名分支给push上去。
比如，我在liwei.dai/v1.8_bi，PR给prove之后，想要push到v1.8_bi去。
另外，我可能此时v1.8_bi这个主分支已经有新的commit合并进去了，我要先pull一下，要想没有merge的commit，需要用如下命令：
```
git pull --rebase origin v1.8_bi
```
之后需要执行如下的push:
```
git push origin liwei.dai/v1.8_bi:v1.8_bi
```

# 更新子模块到最新
```
# First time checkout a repo:
git submodule update --init --recursive


git submodule update --recursive --remote
git submodule update --recursive
git pull --recurse-submodules
```
参考[stackoverflow](https://stackoverflow.com/questions/1030169/easy-way-to-pull-latest-of-all-git-submodules)
另外，可以修改.gitsubmodules文件来重新配置子模块的url和branch。
举例：

1. 
```
[submodule "api"]
    path = api
    url = https://github.com/<another_repo>/api.git
    branch = work-in-progress
```
2. `git submodule sync`: Updates the description of submodules cached by git in .git/modules from the just-edited source of truth specified in .gitmodules.
3. `git submodule update --init --recursive --remote`: Updates the checked-out submodules in the working copy.
4. Commit the changes.

# 查看git alias列表
```
$ git config --list | grep alias
$ git config --get-regexp alias
```
以上两个命令都可以，我本地设置了2个查看log的命令的alis:
```
liwei.dai@framework-01:~/tests/sw_home/ixdnn$ git config --get-regexp alias
alias.lg log --oneline --all --graph
alias.hist log --pretty=format:'%h %ad | %s%d [%an]' --graph --date=short
```

# git diff出现^M
是换行符不一样导致的，需要如下设置：
```
git config  core.whitespace cr-at-eol
```

# git clone a specific tag
```
git clone --depth 1 --branch <tag_name> <repo_url>

e.g.
git clone --depth 1 --branch 0.37.2 https://github.com/apache/incubator-superset.git
```
注：
```
--depth 1: 如果只需要那一个tag的那一个commit位置的branch，而不需要其他所有历史直到那一个commit的所有branch。（省的pull一堆其他branch）
--single-branch: 会下载这一个branch的历史。
```

# git status不看untracked files
```
git status -uno
等价于
git status --untracked-files=no
```
另外，也可以使用`config`来设置：
```
git config status.showuntrackedfiles no
```
# server certificate verification failed SOLUTION
```
$ git push -u origin master
fatal: unable to access 'https://my.git.com:port/user_name/project.git/':
server certificate verification failed. CAfile: /etc/ssl/certs/ca-certificates.crt CRLfile: none
```
解决方法参考链接：https://cynthiachuang.github.io/Git-Https-Server-Certificate-Verification-Failed-Solution/
简单粗暴的设置：
```
git config --global http.sslVerify false
```
让git永久略过SSL凭证检查。

# centos更新git
centos里的git好像是1.8版本的，太旧了。
```
# retrieve and check CENTOS_MAIN_VERSION (6 or 7):
CENTOS_MAIN_VERSION=$(cat /etc/centos-release | awk -F 'release[ ]*' '{print $2}' | awk -F '.' '{print $1}')
echo $CENTOS_MAIN_VERSION
# output should be "6" or "7"

# Install IUS Repo and Epel-Release:
yum install -y https://repo.ius.io/ius-release-el${CENTOS_MAIN_VERSION}.rpm
yum install -y epel-release 

# re-install git:
yum erase -y git*
yum install -y git-core

# check version:
git --version
# output: git version 2.24.3
```
新的方法：
```
sudo yum -y remove git
sudo yum -y install https://packages.endpointdev.com/rhel/7/os/x86_64/endpoint-repo.x86_64.rpm
sudo yum install -y git
```

# git add but ignore some dirs
```
git add -- . ':!<path>'
```

# git clone报错
```
liwei.dai@s-113-1-4:~/tests/github$ git clone https://github.com/wang-xinyu/pytorchx
Cloning into 'pytorchx'...
fatal: unable to access 'https://github.com/wang-xinyu/pytorchx/': server certificate verification failed. CAfile: /etc/ssl/certs/ca-certificates.crt CRLfile: none
liwei.dai@s-113-1-4:~/tests/github$ git config --global http.sslverify "false"
```

# git commit message分类
```
Specify the type of commit:
feat: The new feature you're adding to a particular application
fix: A bug fix
style: Feature and updates related to styling
refactor: Refactoring a specific section of the codebase
test: Everything related to testing
docs: Everything related to documentation
chore: Regular code maintenance.[ You can also use emojis to represent commit types]
```