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