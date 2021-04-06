# 定义和声明
不同于我更熟悉的python语言，C++里的变量有声明和定义的区别。这里记录一下相关的知识。
一开始，我印象当中，定义是要给一个变量一个初始值的，如果没有传一个初始值，那么就不是定义，比如`int sum = 0;`是一个定义，而`int value;`就只是一个声明。
不过这其实是:x:错误:x:的。

回头看了一下C++ primer第五版，page 38, 2.2.1变量定义的部分，变量定义的时可以为一个或多个变量赋初值，当然也可以完全不赋初值。
```
int sum = 0, value, units_sold = 0; // sum, value和units_sold都是int，sum和units_sold的初始值为0
Sales_item item; // item的类型是Sales_item
std::string book("0-201-78345-X"); // book通过一个string字面值初始化

double salePrice = applyDiscount(price, discount); // 调用applyDiscount函数，用返回值来初始化salePrice
```

另外，变量的初始化有多种方法。在C++中，初始化时一个异常复杂的问题。上面用`=`来初始化变量，要注意与赋值区分开来。在C++中，初始化和赋值是两个完全不同的操作。初始化不是赋值，初始化的含义是创建变量时赋予其一个初始值，而赋值的含义是把对象的当前值擦除，而以一个新值来替代。
其实也就是说，赋值操作必须建立在对象已经有了一个值的基础上，否则是在进行初始化。

实际上，变量提供了一个具名的、可供程序操作的:bell:存储空间:bell:。C++中每个变量都有其数据类型，数据类型决定着变量所占内存空间的大小和布局方式、该空间能存储的值的范围，以及变量能参与的运算。

:bell:变量声明规定了变量的类型和名字，在这一点上定义与之相同。**但是除此之外，定义还申请存储空间，也可能会为变量赋一个初值。**:bell:

## 列表初始化
C++11中规定的，用花括号括起来，比如：
```
int sum = 0;
int sum = {0};
int sum(0);
int sum{0};
```
这四条都可以定义病初始化sum为0。

## 默认初始化
如果定义时没有指定初值，则变量被默认初始化。默认值到底是什么由变量类型决定，同时定义变量的位置也会对此有影响。
如果是内置类型的变量未被显式初始化，它的值由定义的位置决定。定义于任何函数体之外的变量被初始化为0。![#f03c15](https://via.placeholder.com/15/f03c15/000000?text=+)`定义在函数体内部的内置类型变量将不被初始化。一个未初始化的内置类型变量的值是未定义的，如果试图拷贝或以其他形式访问此类值将引发错误。`
绝大多数类都支持默认初始化。比如：
```
std::string empty; // empty被默认初始化为一个空串
Sales_item item; // 被默认初始化的Sales_item对象
```

## 声明和定义的关系
C++支持分离式编译(separate compilation)机制，该机制允许将程序分割为若干个文件，每个文件可以被独立编译。
那么就要有在多个文件中共享代码的方法，这个时候就是声明和定义要区分开来的原因。声明使得名字为程序所知，定义则负责创建与名字关联的实体。通俗地讲，声明就是说there is xxx somewhere; 定义则是here it is!

变量声明规定了变量的类型和名字，在这一点儿定义与之相同。但是除此之外，定义还申请存储空间，也可能会为变量赋初值。

如果想声明一个变量而非定义它，就要在变量前面加上关键字`extern`，而且不要显式初始化变量：
```
extern int i; // 声明而非定义i
int j; // 声明并定义
```
任何包含了显式初始化的声明即成为定义。对于`extern`声明的变量，如果赋初值，就抵消了`extern`的作用，就不再是声明，而是定义了：
```
extern double pi = 3.1416; // 定义
```
如果在函数体内部，试图初始化一个由`extern`关键字标记的变量，将引发错误。

以下资料来源于[cprogramming.com](https://www.cprogramming.com/declare_vs_define.html#:~:text=A%20declaration%20provides%20basic%20attributes,where%20that%20variable%20is%20stored.)

## What it Means to Declare Something in C and C++
When you declare a variable, a funciton, or even a class all you are doing is saying: there is something with this name, and it has this type. The compiler can then handle most(**but not all**) uses of that name without needing the full definition of that name. Declaring a value --without defining it -- allows you to write code that the compiler can understand without having to put all of the details. This is particularly useful if you are working with multiple source files, and you need to use a function in multiple files. You don't want to put the body of the function in multiple files, but you do need to provide a declaration for it.

## What it Means to Define something in C and C++

Defining something means providing all of the necessary information to create that thing in its entirety. Defining a funciton means providing a function body; defining a class means giving all of the methods of the class and the fields. Once something is defined, that also counts as declaring it; so you can often both declare and define a function, class or variable at the same time. But you don't have to.

For example, having a declaration is often good enough for the compiler. You can write code like this:
```
int func();

int main()
{
    int x = func();
}

int func()
{
    return 2;
}
```

Since the compiler knows the return value of func, and the number of arguments it takes, it can compile the call to func even though it doesn't yet have the definition. In fact, the definition of the method func could go into another file!

You can also decalre a class without defining it
```
class MyClass;
```
❌ Code that needs to know the **details** of what is in MyClass can't work. ❌  -- you can't do this:
```
class MyClass;
MyClass an_object;
class MyClass
{
    int _a_field;
};
```
Because the compiler needs to know **the size of the variable an_object**, and it can't do that from the declaration of MyClass; it needs the definition that shows up below.
(注：所以，我们要把类本身的定义也写在头文件里，这样我们在import这个头文件的时候，就有了类的定义，就可以像上面那样声明相应的类的对象，来使用这个类了。因为有了类本身的定义之后，我们就可以知道它有哪些数据成员，应该给它分配多少的存储空间了。至于类的成员函数的实现，完全可以放在源文件当中，在链接的时候再去找就可以。)

## Declaring and Defining Variables with Extern

Most of the time, when you declare a variable, you are also providing the definition. What does it mean to define a variable, exactly? It means you are telling the compiler **where to create the storage for that variable**. For example, if you write:
```
int x;
int main()
{
    x = 3;
}
```
The line `int x;` both declares and defines the variable; it effectively says, "create a variable named x, of type int. Also the storage for the variable is that it is a global variable defined in the object file associated with this source file." That's kind of weird, isn't it? What is going on is that someone else could actually write a second source file that has this code:
```
extern int x;
int func()
{
    x = 3;
}
```
Now the use of **extern** is creating a declaration of a variable but NOT defining it; it is saying that the storage for the variable is somewhere else. Technically, you could even write code like this.
```
extern int x;
int func()
{
    x = 3;
}
int x;
```
And now you have a declaration of x at the top of the program and a definition at the bottom. But usually extern is used when you want to access a global variable declared in another source file, as I showed above, and then link the two resulting object files together after compilation. Using extern to declare a global variable is pretty much the same thing as using a function declaration to declare a function in a header file. (In fact, you'd generally put extern in a header file rather than putting it in a source file.)

In fact, if you put a variable into a header file and do not use extern, you will run into the inverse problem of an undefined symbol; you will have a symbol with multiple definitions, with an error like "redefinition of 'foo'". This will happen when the linker goes to link together multiple object files.

## Common Cases

If you want to use a function across multiple source files, you should declare the function in one head file (.h) and then put the function definition in one source file (.c or .cpp). All code that uses the function should include just the .h file, and you should link the result object files with the object file from compiling the source file.

If you want to use a class in multiple files, you should put the class definition in a header file and define the class methods in a corresponding source file. (You can also use inline functions for the methods.)

If you want to use a variable in multiple files, you should put the declaration of the variable using the extern keyword in one header file, and then include that header file in all source files that need that variable. Then you should put the definition of that variable in one source file that is linked with all the object files that use that variable.

## Tensorflow源码例子

在`tensorflow/tensorflow/core/kernels`目录下，使用`grep -wrn "extern"`搜索，有大量使用`extern`的代码。
```
...
where_op.cc:220:  extern template struct NumTrue<GPUDevice, T, Tindex>
where_op.cc:238:  extern template struct Where<GPUDevice, Dims, T, Tindex>;
```
但是，大多数都是.cc的文件，头文件比较少。不妨以`where_op`为例，探究一下。
```
ll where_op*
```
结果：
```
-rw-r--r-- 1 root root 14102 Mar 26 06:53 where_op.cc
-rw-r--r-- 1 root root  2374 Mar 26 06:53 where_op.h
-rw-r--r-- 1 root root 13694 Mar 26 06:53 where_op_gpu.cu.h
-rw-r--r-- 1 root root   774 Mar 26 06:53 where_op_gpu_impl_1.cu.cc
-rw-r--r-- 1 root root   774 Mar 26 06:53 where_op_gpu_impl_2.cu.cc
-rw-r--r-- 1 root root   774 Mar 26 06:53 where_op_gpu_impl_3.cu.cc
-rw-r--r-- 1 root root   774 Mar 26 06:53 where_op_gpu_impl_4.cu.cc
-rw-r--r-- 1 root root   774 Mar 26 06:53 where_op_gpu_impl_5.cu.cc
-rw-r--r-- 1 root root   774 Mar 26 06:53 where_op_gpu_impl_6.cu.cc
-rw-r--r-- 1 root root   774 Mar 26 06:53 where_op_gpu_impl_7.cu.cc
-rw-r--r-- 1 root root   774 Mar 26 06:53 where_op_gpu_impl_8.cu.cc
```
比如这个声明的模板类Where，先看看where_op.cc文件：
```
#define DECLARE_GPU_WHERE_INDEX(Dims, T, Tindex)                  \
  template <>                                                     \
  Status Where<GPUDevice, Dims, T, Tindex>::Compute(              \
      OpKernelContext* ctx, const GPUDevice& d,                   \
      typename TTypes<T, Dims>::ConstTensor input,                \
      typename TTypes<int64>::Matrix output, Tindex* found_true); \
  extern template struct Where<GPUDevice, Dims, T, Tindex>;
#define DECLARE_GPU_WHERE(Dims, T)         \
  DECLARE_GPU_WHERE_INDEX(Dims, T, int32); \
  DECLARE_GPU_WHERE_INDEX(Dims, T, int64);

#define DECLARE_GPU_WHERE_TYPES(T) \
  DECLARE_GPU_WHERE(1, T);         \
  DECLARE_GPU_WHERE(2, T);         \
  DECLARE_GPU_WHERE(3, T);         \
  DECLARE_GPU_WHERE(4, T);         \
  DECLARE_GPU_WHERE(5, T);         \
  DECLARE_GPU_WHERE(6, T);         \
  DECLARE_GPU_WHERE(7, T);         \
  DECLARE_GPU_WHERE(8, T);

TF_CALL_WHERE_GPU_TYPES(DECLARE_GPU_WHERE_TYPES);

#undef DECLARE_GPU_WHERE_TYPES
#undef DECLARE_GPU_WHERE
#undef DECLARE_GPU_WHERE_INDEX
```
有点复杂，这里涉及到了几个宏，本来只想看个简单的例子，结果给我一大堆宏。
那就来吧，一层一层追溯一下。
首先，macro DECLARE_GPU_WHERE_INDEX是一个声明，声明了2个东西，一个是模板特例化的Where::Compute方法，另外是where。
第二，macro DECLARE_GPU_WHERE会调用2次DECLARE_GPU_WHERE_INDEX，分别对int32和int64。
第三，macro DECLAER_GPU_WHERE_TYPES会调用8次DECLARE_GPU_WHERE_INDEX，分别对Dims=1 ~ 8使用。
最后，macro TF_CALL_WHERE_GPU_TYPES会接受前面的DECLAER_GPU_WHERE_TYPES作为参数。得去看看这个宏的定义。
找到了，在where_op.h文件中一开头：
```
#define TF_CALL_WHERE_GPU_TYPES(m) \
  TF_CALL_int8(m);                 \
  TF_CALL_uint8(m);                \
  TF_CALL_int64(m);                \
  TF_CALL_float(m);                \
  TF_CALL_double(m);               \
  TF_CALL_complex64(m);            \
  TF_CALL_complex128(m);           \
  TF_CALL_bool(m);
```
也就是说会对传参m分别调用一些列的宏，这些宏看名字，应该是针对不同的数据类型，调用这个宏。去看一下其中一个例子TF_CALL_float(m)吧。
位于register_types.h文件中：
```
#define TF_CALL_float(m) m(float)
```
果然，直接对传入的宏`m`，给它一个参数`float`。也就是说，比如`DECLARE_GPU_WHERE(1, T);`被换成`DECLARE_GPU_WHERE(1, float);`进一步的，变成`DECLARE_GPU_WHERE_INDEX(1, float, int32);`以及`DECLARE_GPU_WHERE_INDEX(1, float, int64);`最后变成对前面的`Where::Compute`方法和`where`的声明。
这里有点像for循环的感觉。
ps，另外，这个register_types.h文件一开头也说明了`TF_CALL_XXX_TYPES(m)`的用途，用法：
```
// Each of these TF_CALL_XXX_TYPES(m) macros invokes the macro "m" multiple
// times by passing each invocation a data type supported by TensorFlow.
//
// The different variations pass different subsets of the types.
// TF_CALL_ALL_TYPES(m) applied "m" to all types supported by TensorFlow.
// The set of types depends on the compilation platform.
//.
// This can be used to register a different template instantiation of
// an OpKernel for different signatures, e.g.:
/*
   #define REGISTER_PARTITION(type)                                      \
     REGISTER_KERNEL_BUILDER(                                            \
         Name("Partition").Device(DEVICE_CPU).TypeConstraint<type>("T"), \
         PartitionOp<type>);
   TF_CALL_ALL_TYPES(REGISTER_PARTITION)
   #undef REGISTER_PARTITION
*/
```
常被用来注册OpKernel的不同的模板实例化。

回到extern的问题上，看了一下，是在where_op.h头文件中有Where类的定义，里面只有一个方法，即Compute。Compute方法的具体定义不在这个头文件里。
针对GPUDevice版本的Compute是在where_op_gpu.cu.h。并且最后也有一些类似的宏定义：
```
#define DECLARE_GPU_SPEC_INDEX(Dims, T, TIndex) \
  template struct Where<GPUDevice, Dims, T, TIndex>

#define DECLARE_GPU_SPEC(T)                           \
  DECLARE_GPU_SPEC_INDEX(GPU_PROVIDED_DIM, T, int32); \
  DECLARE_GPU_SPEC_INDEX(GPU_PROVIDED_DIM, T, int64)

TF_CALL_WHERE_GPU_TYPES(DECLARE_GPU_SPEC);

#undef DECLARE_GPU_SPEC
#undef DECLARE_GPU_SPEC_INDEX
```
这里也是:red_circle:定义:red_circle:了一堆Where类，只是模板的参数不同而已。
只是我不明白前面那个where_op.cc里为什么要声明Where呢？没有看到它里面对Where的使用啊。