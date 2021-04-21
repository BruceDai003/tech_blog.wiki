# ABI
发现编译有的时候会加上一个选项：`-D_GLIBCXX_USE_CXX11_ABI=0`，搜了一下，找到[GCC C++ Dual ABI](https://docs.computecanada.ca/wiki/GCC_C%2B%2B_Dual_ABI)。是编译器版本不同的话，比如gcc从4.9到5.1版本，里面的ABI（application binary interface）有比较大的变动。如果部分代码是用以前的4.9版本编译的，现在转成5.1版本编译，ABI的不同会造成在链接的时候符号不同，报错。所以，通过指定`-D_GLIBCXX_USE_CXX11_ABI=0`，可以使得gcc使用旧的ABI来编译。
通过添加这个选项可以解决比如如下的问题：
```
 .../extensions.hpp(38): error: “std::list” is ambiguous
```
当然了，不一定是`std::list`。

因为C++的编译器会对所有`extern "C++"`的符号名字进行名字重整，而怎么重整（name mangling）取决于编译器自身的算法。而ABI要用到这些重整后的名字来把库和编译的代码链接到一起。ABI有时候会变化，所以会导致名字不一致。