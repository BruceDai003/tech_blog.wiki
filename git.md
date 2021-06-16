# 我在windows的换行符和linux不一样了啊
---
[github doc设置参考](https://docs.github.com/en/github/using-git/configuring-git-to-handle-line-endings#platform-all)

# format-patch
---
将多个commit合并成一个patch打包出来，需要加上--stdout
```
git format-patch -k 863f0c3ade3..5952ff44d1 --stdout > amp.patch
```