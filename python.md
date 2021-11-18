# Call a func in a module from its string name
[stackoverflow question](https://stackoverflow.com/questions/3061/calling-a-function-of-a-module-by-using-its-name-a-string)
1. 一种方式是使用getattr，或者globals()字典：
比如，foo模块下的bar方法的调用：
```
import foo
result = getattr(foo, 'bar')()
```
如果已经在foo模块下：
```
methodToCall = globals()['bar']
```
如果进一步的，包括模块名字也是一个string，需要动态获取：
```
module = __import__('foo')
func = getattr(module, 'bar')
func()
```
2. 使用`eval`方法, **比较而言getattr() is elegant (and about 7x faster) method**：
```
# import module, call module function, pass parameters and print retured value with eval():
import random
bar = 'random.randint'
randint = eval(bar)(0,100)
print(randint) # will print random int from <0;100)

# also class method returning (or not) value(s) can be used with eval: 
class Say:
    def say(something='nothing'):
        return something

bar = 'Say.say'
print(eval(bar)('nice to meet you too')) # will print 'nice to meet you' 
```
如果上面调用的模块或类不存在，会抛出`NameError`的异常。如果函数不存在，或抛出`AttributeError`的异常。这样可以用来处理异常/错误：
```
# try/except block can be used to catch both errors
try:
    eval('Say.talk')() # raises AttributeError because function does not exist
    eval('Says.say')() # raises NameError because the class does not exist
    # or the same with getattr:
    getattr(Say, 'talk')() # raises AttributeError
    getattr(Says, 'say')() # raises NameError
except AttributeError:
    # do domething or just...
    print('Function does not exist')
except NameError:
    # do domething or just...
    print('Module does not exist')
```
# Get colored output on terminal
[参见](https://stackoverflow.com/questions/287871/how-to-print-colored-text-to-the-terminal)
我使用了其中一个comment提到的sty模块，可以方便的打印，不过怎样打印的比较美观，这是另一个问题了。:(

# pytest
使用比较简单，常用的flag比如
```
-v: verbose
-k: 过滤,根据要测试的名称的substring来match。可以结合not, and, or。比如 -k "not CPU and not Complex"
--junitxml="bi_autograd_cuda.xml": 输出到xml文件。
--collect-only [-q(q)]: 不实际跑测试，只收集test case名称。-q, -qq可以得到更简洁的输出。
-m: 指定marker

例子:
pytest test_autograd.py -v --collect-only -qq 2>&1 | tee "nv_collect2.log" 

pytest -v test_autograd.py::TestAutogradDeviceTypeCUDA::test_LSTM_grad_and_gradgrad_cuda --junitxml="bi_autograd_cuda_lstm.xml"
```

pytest可以从node ids来筛选测试项。如果已经在一个文本文件里有逐行的node ids，要从文本读取，然后pytest测试，可以使用如下命令：
```
pytest `cat foo.txt | tr '\n' ' '`
```
相当于如下测试（例子）：
```
pytest tests_directory/foo.py::test_001 tests_directory/bar.py::test_some_other_test
```

# pip install fails (SSL certificate error)
问题描述：
`pip install pytest`
结果：
pip install fails with "connection error: [SSL: CERTIFICATE_VERIFY_FAILED] certificate verify failed (_ssl.c:598)"

```
pip install --trusted-host pypi.org --trusted-host files.pythonhosted.org pip setuptools
```

# tensorflow distributed training设置
参考https://github.com/tensorflow/tensorflow/issues/21470#issuecomment-422506263，如果NCCL不支持，可以换成别的方式。

# 画图，同一个xaxis，两个yaxis
```
import pandas as pd
import matplotlib.pyplot as plt

df = pd.DataFrame({"date": ["2018-01-01", "2018-01-02", "2018-01-03", "2018-01-04"],
                   "column1": [555,525,532,585], 
                   "column2": [50,48,49,51]})

ax = df.plot(x="date", y="column1", legend=False)
ax2 = ax.twinx()
df.plot(x="date", y="column2", ax=ax2, legend=False, color="r")
ax.figure.legend()
plt.show()
```

```
ax1 = df1.plot()

ax2 = ax1.twinx()
ax2.spines['right'].set_position(('axes', 1.0))
df2.plot(ax=ax2)

ax3 = ax1.twinx()
ax3.spines['right'].set_position(('axes', 1.1))
df3.plot(ax=ax3)

....
```