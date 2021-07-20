# gdb python can't attach to process
如果出现这种错误，需要在一开始添加如下语句：
`echo 0 |sudo tee /proc/sys/kernel/yama/ptrace_scope`
参考：https://mozillazg.com/2017/07/debug-running-python-process-with-gdb.html
