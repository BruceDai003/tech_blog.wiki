关于CMake的学习笔记，目前主要学习来源是这个[github的项目](https://github.com/ttroy50/cmake-examples/)

# [Install cmake](https://graspingtech.com/upgrade-cmake/)
```
sudo apt install build-essential libssl-dev
wget https://github.com/Kitware/CMake/releases/download/v3.20.2/cmake-3.20.2.tar.gz
tar -zxvf cmake-3.20.2.tar.gz
cd cmake-3.20.2
./bootstrap
make 
sudo make install 
```

# Basic command list:
---
* [cmake_minimum_required(VERSION 3.5)](https://cmake.org/cmake/help/v3.18/command/cmake_minimum_required.html?highlight=cmake_minimum_required) | 最低版本，其实也可以设置最高版本。
* [project(hello_cmake)](https://cmake.org/cmake/help/v3.18/command/project.html?highlight=project) | 设置project的名字，同时存入PORJECT_NAME变量，如果是顶层的CMakeLists.txt中使用，也会存入变量CMAKE_PROJECT_NAME。另外，PROJECT_SOURCE_DIR的值变成hello_cmake_SOURCE_DIR, PROJECT_BINARY_DIR的值变成hello_cmake_BINARY_DIR。另外还有一些可选参数，比如VERSION, DESCRIPTION, LANGUAGES等等，缺省值为空的string。
* [add_executable(hello_cmake main.cpp)](https://cmake.org/cmake/help/v3.18/command/add_executable.html?highlight=add_executable#command:add_executable) | 从源文件构建一个可执行文件目标hello_cmake，可以跟多个源文件。
* [set(SOURCES src/Hello.cpp sec/main.cpp)](https://cmake.org/cmake/help/v3.18/command/set.html?highlight=set#command:set) | 设置变量：可以是普通变量，缓存变量或者环境变量。如果不指定值，相当于进行unset操作。[对于CMake的变量的解释](https://github.com/BruceDai003/tech_blog/wiki/CMake#variables)
* [target_include_directories(target PRIVATE ${PROJECT_SOURCE_DIR}/include)](https://cmake.org/cmake/help/v3.18/command/target_include_directories.html?highlight=target_include_directories#command:target_include_directories) | 编译target的时候，引入该目录。其中<target>必须是通过命令`add_executable()`或者`add_library()`创建的，并且不能是一个`ALIAS target`。这里就相当于对clang++/g++添加了 -I/${PROJECT_SOURCE_DIR}/include的选项。
```
target_include_directories(<target> [SYSTEM] [BEFORE]
  <INTERFACE|PUBLIC|PRIVATE> [items1...]
  [<INTERFACE|PUBLIC|PRIVATE> [items2...] ...])
```
如果`BEFORE`指定了，那么内容会以往前添加，而不是默认往后追加的方式来设置。
* [add_library(hello_library STATIC src/Hello.cpp)](https://cmake.org/cmake/help/v3.18/command/add_library.html?highlight=add_library#command:add_library) | 添加一个库target。其中source files可以忽略不写，之后再用`target_sources()`来添加。
```
add_library(<name> [STATIC | SHARED | MODULE]
            [EXCLUDE_FROM_ALL]
            [source1] [source2 ...])
```
这里可以指定要编译得到的库是静态的，动态的，或者是一个module。静态的就是在编译的阶段嵌入到相应的调用的源码里，动态的就是在链接的时候，动态调用。`MODULE`的没有怎么接触，看介绍也是在运行时动态加载的。
* [target_link_libraries(hello_binary PRIVATE hello_library)](https://cmake.org/cmake/help/v3.18/command/target_link_libraries.html?highlight=target_link_libraries#command:target_link_libraries) | 给目标hello_binary这个可执行文件添加一个静态库libhello_library.a。注意，这里的PRIVATE权限说明，如果有别的target，添加了hello_binary作为它的include_xxx，那么这个hello_library并不会作为那个target的链接的库。并且，如果hello_library这个库target如果它的include_directories是PUBLIC或者INTERFACE类型的，会被hello_binary给include进去。
另外:
```
add_executable(hello_binary
    src/main.cpp
)

target_link_libraries( hello_binary
    PRIVATE
        hello_library
)
```
编译器调用的命令是：
```
/usr/bin/c++ CMakeFiles/hello_binary.dir/src/main.cpp.o -o hello_binary -rdynamic libhello_library.a
```

* [add_library(hello::library ALIAS hello_library)](https://cmake.org/cmake/help/v3.18/command/add_library.html?highlight=add_library#alias-libraries) | 添加一个alias target，hello::library。但是这个target并不会作为生成的make的target。

# Variables
---
变量都是string类型，不过一些命令会把这些string类型的变量当做别的类型来做处理。`set()`和`unset()`命令是显示地用来设置或取消设置一个变量，不过其他一些命令也可以修改变量值。

变量都有动态范围。对变量的`set`或者`unset`都会在当前范围产生一个绑定：
*Function Scope*

使用`function()`命令产生的命令，会产生新的绑定范围。

*Directory Scope*

每一个目录都有自己的变量绑定。

*Persistent Cache*
CMake另外存储一组cache变量，会在一个项目构建树的多次运行中保留值。缓存变量有自己独立的范围绑定，只能通过显示的请求来修改，比如在`set()`和`unset()`方法里通过`CACHE`选项设置。

当计算变量的值时，CMake首先搜索function的调用栈，如果没有，再往上搜索当前目录范围。没有找到的话，再到cache里搜索。如果还是没有，就设置为空的string。`CACHE{VAR}`语法可以用来直接查询缓存变量。

# 环境变量
---
环境变量像普通变量那样，但是有几个区别：
* 范围：全局范围，不用缓存。
* 引用：方式是`$ENV{<variable>}`


