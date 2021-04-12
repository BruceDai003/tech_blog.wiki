关于CMake的学习笔记，目前主要学习来源是这个[github的项目](https://github.com/ttroy50/cmake-examples/)

Basic command list:
* [cmake_minimum_required(VERSION 3.5)](https://cmake.org/cmake/help/v3.18/command/cmake_minimum_required.html?highlight=cmake_minimum_required) | 最低版本，其实也可以设置最高版本。
* [project(hello_cmake)](https://cmake.org/cmake/help/v3.18/command/project.html?highlight=project) | 设置project的名字，同时存入PORJECT_NAME变量，如果是顶层的CMakeLists.txt中使用，也会存入变量CMAKE_PROJECT_NAME。另外，PROJECT_SOURCE_DIR的值变成hello_cmake_SOURCE_DIR, PROJECT_BINARY_DIR的值变成hello_cmake_BINARY_DIR。另外还有一些可选参数，比如VERSION, DESCRIPTION, LANGUAGES等等，缺省值为空的string。
* [add_executable(hello_cmake main.cpp)](https://cmake.org/cmake/help/v3.18/command/add_executable.html?highlight=add_executable#command:add_executable) | 从源文件构建一个可执行文件目标hello_cmake，可以跟多个源文件。
* [set(SOURCES src/Hello.cpp sec/main.cpp)](https://cmake.org/cmake/help/v3.18/command/set.html?highlight=set#command:set) | 设置变量：可以是普通变量，缓存变量或者环境变量。如果不指定值，相当于进行unset操作。