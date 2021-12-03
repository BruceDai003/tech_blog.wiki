# ixdnn替换cudnn
---
只需要修改一下链接库文件即可，但是libixdnn.so是用clang-8在NV环境下编译的ixdnn，不能用在min镜像编译的ixdnn
```
cd /usr/lib/x86_64-linux-gnu/
sudo mv libcudnn.so.7.2.1 libcudnn.so.7.2.1.bak
sudo cp ~/libixdnn.so ./
sudo ln -sf libixdnn.so libcudnn.so.7
```

# 如何在NV环境下编译ixdnn?
---
1. 进入NV容器和环境
2. 安装clang-8, `sudo apt install clang-8`, 安装完了输入clang-8试试看是否安装成功了。
3. 安装cmake 3.18.4, `sudo bash cmake-3.18.4-Linux-x86_64.sh --prefix=/usr/local`
注意这个脚本是安装cmake，如果只是下载了一个源码文件，还需要再去安装。另外，这个脚本文件是在`wget http://10.201.40.22/files/sw_home/cmake-3.18.4-Linux-x86_64.sh`下载的。
安装完，输入cmake试试看是否安装成功了。
另外在安装过程中，会又关于路径的询问，选择n
4. 进入ixdnn，到相应的分支，更新到最新的commit。可能需要先`git reset --hard #prev_commit_id`
5. `mkdir build_nv; cd build_nv;`然后`cat ../README.md`查看ixdnn的安装帮助，执行`cmake -DCONVPREFIX=ON ..`即可安装
注：可能会提示找不到clang-7和clang++-7，设置一下软连接即可：
```
sudo ln -sf clang-8 /usr/bin/clang-7
sudo ln -sf clang++-8 /usr/bin/clang++-7
```
最后在make的时候加上使用10个CPU核的参数：make -j10
然后ll可以看到libixdnn.so已经安装成功了。


# 如何在编译NV底下的tf?

1. 首先需要在sw_home/tensorflow切换到tf1.15_nv分支，然后`git pull`之后，做你要的相应的修改。
2. 进入nv容器和环境, incontnv2, nv
3. `./config_tf.sh`
4. `./build_tf.sh`
5. `pip uninstall tf`
6. `pip install build_pip/XXXX.whl`

在编译TF的时候，可能会报类似如下的错误，需要添加头文件路径：
```
ERROR: /root/.cache/bazel/_bazel_lwdai/309f4fcd27365744003d6fa697d7046f/external/zlib_archive/BUILD.bazel:5:1: undeclared inclusion(s) in rule '@zlib_archive//:zlib':
this rule is missing dependency declarations for the following files included by 'external/zlib_archive/zutil.c':
  '/usr/lib/clang/10.0.0/include/stddef.h'
  '/usr/lib/clang/10.0.0/include/__stddef_max_align_t.h'
  '/usr/lib/clang/10.0.0/include/limits.h'
  '/usr/lib/clang/10.0.0/include/stdarg.h'
build过程中可能会出现如下错误：
ERROR: /root/.cache/bazel/_bazel_ubuntu/e0dfad78e2ce83e2cbd6fe79f038d604/external/double_conversion/BUILD.bazel:12:1: undeclared inclusion(s) in rule '@double_conversion//:double-conversion':
this rule is missing dependency declarations for the following files included by 'external/double_conversion/double-conversion/diy-fp.cc':
  '/usr/lib/clang/10.0.0/include/stddef.h'
  '/usr/lib/clang/10.0.0/include/stdint.h'
```
还没找到根本解决方法，暂时workaround是在tensorflow源码目录编辑文件：
```
vim bazel-tensorflow/../../external/local_config_cuda/crosstool/BUILD
```
然后在`“cc-compiler-local-config”`的`builtin_include_directories`中增加`“/usr/lib/clang/10.0.0/include”`目录：
(注意，如果是用的clang7.0.0，那就换成clang7.0.0)
```
cc_toolchain_config(
    name = "cc-compiler-local-config",
    cpu = "local",
    builtin_include_directories = ["/usr/include/c++/7.5.0", "/usr/include/x86_64-linux-gnu/c++/7.5.0", "/usr/include/c++/7.5.0/backward", "/usr/local/include", "/usr/lib/clang/10.0.0/include", "/usr/lib/llvm-10/lib/clang/10.0.0/include", "/usr/include/x86_64-linux-gnu", "/usr/include"],
    extra_no_canonical_prefixes_flags = [],
    host_compiler_path = "/usr/bin/clang-10",
    host_compiler_prefix = "/usr/bin",
    ......
```

# NV环境编译ixblas
---
```
cmake  -DCUDA_COMPILER=clang -DCMAKE_CXX_COMPILER=clang++ .. && make -j88
```

# 在BI使用ixprof
---
```
export UMD_ENABLEPROFILE=1
/opt/sw_home/local/cuda/bin/ixprof --print-gpu-trace /usr/bin/python "test_Conv3DBackpropInputV2.py -id 16 -h 16 -w 16 -c 32 -k 128 -fd 2 -r 2 -s 2"
```
# ixdnn/cudnn的API logging
参考：https://docs.nvidia.com/deeplearning/cudnn/developer-guide/index.html#api-logging
比如
```
CUDNN_LOGINFO_DBG=1 CUDNN_LOGDEST_DBG=stdout python test_Conv2d.py
CUDNN_LOGINFO_DBG=1 CUDNN_LOGDEST_DBG=conv2d.log python test_Conv2d.py
CUDNN_LOGINFO_DBG=1 CUDNN_LOGDEST_DBG=conv2d_%Y_%m_%d_%H_%M_%S_%i.txt python test_Conv2d.py
其中%i会替换为相应的进程号，这样如果有多个进程，可以分别写到不同的文件中，比如DDP的时候就比较方便一些。
```
可以看到传参等。
这里有一个parse cudnn的API logging文件的脚本：https://gist.github.com/ppwwyyxx/b28c0dc3062fdae5f0a47801afae35ba


# 在包含bic的镜像里编译dnn的步骤
```
 make install-bic install-sdk_bic build-dnn install-dnn install-ilcc install-sdk
```