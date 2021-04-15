# [Why using do {} while(0)](http://bruceblinn.com/linuxinfo/DoWhile.html)
---
为了让多条语句编程一个块语句，防止预处理器拷贝宏的代码到源码的时候，发生意外的错误，比如在if语句里，没有花括号的块语句，只有后面一句跟在if后面执行；或者有if() MACRO; else的情况，会把这个else给steal走。
即：
```
if (condition)
    foo;
else
    bar;

# 如果这样定义宏foo会出错：
#define foo \
    if (condition) \
	statement

# 因为会被解析成：
if (condition)
    if (condition)
	statement;
else
	bar;

# 应该定义成：
#define foo \

	do { \

		statement_1; \

		statement_2; \

	} while (0)
```