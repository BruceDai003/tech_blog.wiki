# [c.template GetValue<I>()是什么用法？](https://stackoverflow.com/questions/8463368/template-dot-template-construction-usage)
---
GetValue是一个有依赖的名字，必须显式告诉编译器c后面的调用是一个函数模板，而不是数据成员，以此来避免二义性。
加了.template之后，就不会造成被编译器解析成：
```
((c.GetValue) < I) > ()
```
的尴尬情况。此时编译器以为GetValue时一个数据成员。这很没道理，所以这个实际上会报错。