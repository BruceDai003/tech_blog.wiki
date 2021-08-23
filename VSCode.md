# Multiple selection
1. 添加多个光标：Alt+Click
2. 在上下添加光标：Ctrl+Alt+Down, Ctrl+Alt+Up
3. 选择当前单词或下一个该单词：Ctrl+D
4. 在当前单词的全部出现的地方添加光标：Ctrl+Shift+L
另外，对应的配置项是：editor.multiCursorModifier，可以在settings里进行修改。

# Shrink/ expand selection
对于当前的选择项，进行扩展，比如选中整个block。如果是在一个语句中间，会首先expand到整个单词，然后整行，整个block等等。

# 矩形选择
光标位于一个角落后，按住Shift+Alt拖拉到对角即可选中整个区域。

# 高级查找选项
可以进行include files和exclude files的设置。
1. 如果要搜索`example`,会包含文件和文件夹`example`。如果改成`./example`，只会match顶层的`example/`文件夹。
2. 使用,进行多个patterns的分隔。
3. 文件路径必须用`/` forward slashes。
4. 也可以使用glob syntax:
4.1 `*` match 1个或多个
4.2 `?` match 1个
4.3 `**` match任意多个，包括none
4.4 `{}`对条件分组，比如`{**/*.html, **/*.txt}`来match所有的HTML或者text文件
4.5 `[]`声明一个范围的字符用来match。比如`example.[0-9]`用来match example.0, example.1。
注意，还有一个Use Exclude Settings and Ignore Files的按钮，在files to exclude选项旁边。如果设置了，会把.gitignore里的文件给exclude掉。