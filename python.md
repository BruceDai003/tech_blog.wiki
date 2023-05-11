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
```
# data:
data = [
{'global_steps': 91, 'eval_loss': 4.181708812713623, 'eval_mlm_accuracy': 0.3674417734146118},
{'global_steps': 181, 'eval_loss': 4.179933547973633, 'eval_mlm_accuracy': 0.3685380220413208},
{'global_steps': 271, 'eval_loss': 4.166725158691406, 'eval_mlm_accuracy': 0.36839404702186584},
{'global_steps': 361, 'eval_loss': 4.166401386260986, 'eval_mlm_accuracy': 0.36823609471321106},
{'global_steps': 451, 'eval_loss': 4.1480560302734375, 'eval_mlm_accuracy': 0.3693369925022125},
{'global_steps': 541, 'eval_loss': 4.109150409698486, 'eval_mlm_accuracy': 0.37432587146759033},
{'global_steps': 632, 'eval_loss': 4.054654121398926, 'eval_mlm_accuracy': 0.3796979784965515},
{'global_steps': 722, 'eval_loss': 3.99365496635437, 'eval_mlm_accuracy': 0.387213796377182},
{'global_steps': 812, 'eval_loss': 3.932833194732666, 'eval_mlm_accuracy': 0.39437195658683777},
{'global_steps': 902, 'eval_loss': 3.8908047676086426, 'eval_mlm_accuracy': 0.39853864908218384},
{'global_steps': 992, 'eval_loss': 3.8775687217712402, 'eval_mlm_accuracy': 0.40169036388397217},
{'global_steps': 1082, 'eval_loss': 3.7835781574249268, 'eval_mlm_accuracy': 0.41109442710876465},
{'global_steps': 1172, 'eval_loss': 3.639535903930664, 'eval_mlm_accuracy': 0.4269668757915497},
{'global_steps': 1263, 'eval_loss': 3.5030415058135986, 'eval_mlm_accuracy': 0.4417802095413208},
{'global_steps': 1353, 'eval_loss': 3.353104591369629, 'eval_mlm_accuracy': 0.45965468883514404},
{'global_steps': 1443, 'eval_loss': 3.2588915824890137, 'eval_mlm_accuracy': 0.46994131803512573},
{'global_steps': 1533, 'eval_loss': 3.144354820251465, 'eval_mlm_accuracy': 0.4840346574783325},
{'global_steps': 1623, 'eval_loss': 2.919755697250366, 'eval_mlm_accuracy': 0.509578287601471},
{'global_steps': 1713, 'eval_loss': 2.562014102935791, 'eval_mlm_accuracy': 0.5516213774681091},
{'global_steps': 1803, 'eval_loss': 2.2375426292419434, 'eval_mlm_accuracy': 0.5921525359153748},
{'global_steps': 1894, 'eval_loss': 1.9180186986923218, 'eval_mlm_accuracy': 0.6326696872711182},
{'global_steps': 1984, 'eval_loss': 1.6558150053024292, 'eval_mlm_accuracy': 0.6679285764694214},
{'global_steps': 2074, 'eval_loss': 1.5390676259994507, 'eval_mlm_accuracy': 0.6835780739784241},
{'global_steps': 2164, 'eval_loss': 1.4968507289886475, 'eval_mlm_accuracy': 0.6901299953460693},
{'global_steps': 2254, 'eval_loss': 1.4824936389923096, 'eval_mlm_accuracy': 0.6923852562904358},
{'global_steps': 2344, 'eval_loss': 1.4742313623428345, 'eval_mlm_accuracy': 0.6935535073280334},
{'global_steps': 2434, 'eval_loss': 1.4675045013427734, 'eval_mlm_accuracy': 0.6945661306381226},
{'global_steps': 2525, 'eval_loss': 1.456654667854309, 'eval_mlm_accuracy': 0.6959898471832275},
{'global_steps': 2615, 'eval_loss': 1.4588159322738647, 'eval_mlm_accuracy': 0.6956321597099304}
]
x = pd.DataFrame(data)

fig, ax1 = plt.subplots(figsize=(10,6))
color = 'tab:green'
ax1.set_title('Average Percipitation Percentage by Month', fontsize=16)
ax1.set_xlabel('Month', fontsize=16)
ax1.set_ylabel('Avg Temp', fontsize=16, color=color)
ax1 = sns.lineplot(x='global_steps', y='eval_loss', data = x, palette='summer')
ax1.tick_params(axis='y')
ax2 = ax1.twinx()
color = 'tab:red'
ax2.set_ylabel('Avg Percipitation %', fontsize=16, color=color)
ax2 = sns.lineplot(x='global_steps', y='eval_mlm_accuracy', data = x, sort=False, color=color)
ax2.tick_params(axis='y', color=color)
plt.show()
```
其他参考：修改legend等方式：https://jakevdp.github.io/PythonDataScienceHandbook/04.06-customizing-legends.html

# nvidia-cuda11官方镜像安装pip3为9.0.1版本，无法升级

`pip3 install -U pip3`

会报错。
```
pip 9.0.1 from /usr/lib/python3/dist-packages (python 3.6)
root@ed416c6b7dbd:/# pip3 install -U pip3
Exception:
Traceback (most recent call last):
  File "/usr/lib/python3/dist-packages/pip/basecommand.py", line 215, in main
    status = self.run(options, args)
  File "/usr/lib/python3/dist-packages/pip/commands/install.py", line 290, in run
    with self._build_session(options) as session:
  File "/usr/lib/python3/dist-packages/pip/basecommand.py", line 69, in _build_session
    if options.cache_dir else None
  File "/usr/lib/python3.6/posixpath.py", line 80, in join
    a = os.fspath(a)
TypeError: expected str, bytes or os.PathLike object, not int
```
没找到解决办法。

换成python3.7并安装pip3时也报错：
`curl https://bootstrap.pypa.io/get-pip.py | python3.7`
错误大概内容：
`ModuleNotFoundError: No module named 'distutils.util'`
解决办法：
```
sudo apt-get install python3-distutils
sudo apt-get install python3-apt
```

# python使用urllib下载时包ssl证书认证相关错误
全局有效：
```
import ssl
ssl._create_default_https_context = ssl._create_unverified_context
```

# 在相同环境另一个目录安装了另一个版本的包时报错解决方法
比如我一开始用的llvm13，编译的旧的triton。
后来我用了llvm16，编译了新的triton。
安装新triton时遇到错误，尝试去uninstall原来的triton也报错:
```
liwei.dai@ed8839be77d1:~/test/framework/triton$ bash clean_triton.sh 
/usr/local/lib/python3.8/site-packages/setuptools/dist.py:507: UserWarning: The version specified ('2.0.0+') is an invalid version, this may not work as expected with newer versions of setuptools, pip, and PyPI. Please see PEP 440 for more details.
  warnings.warn(
running clean
Found existing installation: triton 2.0.0+corex.20230418060924
ERROR: Exception:
Traceback (most recent call last):
  File "/usr/local/lib/python3.8/site-packages/pip/_internal/cli/base_command.py", line 160, in exc_logging_wrapper
    status = run_func(*args)
  File "/usr/local/lib/python3.8/site-packages/pip/_internal/commands/uninstall.py", line 105, in run
    uninstall_pathset = req.uninstall(
  File "/usr/local/lib/python3.8/site-packages/pip/_internal/req/req_install.py", line 663, in uninstall
    uninstalled_pathset = UninstallPathSet.from_dist(dist)
  File "/usr/local/lib/python3.8/site-packages/pip/_internal/req/req_uninstall.py", line 535, in from_dist
    assert os.path.samefile(
AssertionError: Egg-link /home/liwei.dai/test/framework/triton_llvm16/python does not match installed location of triton (at /home/liwei.dai/test/framework/triton/python)
```
需要执行：
```
python3 -O -m pip uninstall triton
```
才能uninstall之前的triton，egg-link也会删除掉。
然后再去安装新的triton。

# python脚本遇到_sqlite3 ModuleNotFound error解决办法
```
apt-get install libsqlite3-dev
```
然后再去安装python，参考https://computingforgeeks.com/how-to-install-python-3-on-centos/
```
sudo yum -y install wget
wget https://www.python.org/ftp/python/3.8.16/Python-3.8.16.tgz
tar xvf Python-3.8.16.tgz
cd Python-3.8*/
./configure --enable-optimizations
make -j 64
make install
```

# ModuleNotFound _bz2
在NV 25机器python3.8安装triton的时候，遇到这个报错的，
是import tar -> import bz2 -> import _bz2触发的，比较奇怪，我另外的一个环境就没有这个问题，看上去是安装python3.8的时候没有安装这个lib。
于是尝试apt-get install，但是无济于事。于是，最后的办法是从另外一个working的环境拷贝了过来，省的再去重编python了。
文件位置：/usr/local/lib/python3.8/lib-dynload/_bz2.cpython-38-x86_64-linux-gnu.so     