
* [【教程】详解Python中代码缩进（Indent）：影响代码的内在逻辑关系和执行结果](http://www.crifan.com/tutorial_python_indent)
* [解决python中文处理乱码，先要弄懂“字符”和“字节”的差别](http://www.cnblogs.com/huangcong/archive/2013/03/26/2981972.html)
* [PYTHON编码处理-str与Unicode的区别](PYTHON编码处理-str与Unicode的区别)
* [Python编码和Unicode](http://blog.jobbole.com/50345/)
* [用pycharm开发python 在python Console中输出的程序有乱码，含有中文的输出，应该怎么解决类似的乱码的问题](http://segmentfault.com/q/1010000000095285)

	pycharm setting : 

		1.File and Code Template
		
		2.File Encoding

* [What's the difference between subprocess Popen and call (how can I use them)?](#init_0)

<h2 id = "init_0">What's the difference between subprocess Popen and call (how can I use them)?</h2>

There are two ways to do the redirect. Both apply to either subprocess.Popen or subprocess.call.

Set the keyword argument shell = True or executable = /path/to/the/shell and specify the command just as you have it there.

Since you're just redirecting the output to a file, set the keyword argument

stdout = an_open_writeable_file_object
where the object points to the output file.

subprocess.Popen is more general than subprocess.call.

Popen doesn't block, allowing you to interact with the process while it's running,
or continue with other things in your Python program. The call to Popen returns a Popen object.

call does block. While it supports all the same arguments as the Popen constructor,
so you can still set the process' output, environmental variables, etc.,
your script waits for the program to complete, and call returns a code representing the process' exit status.

returncode = call(*args, **kwargs) 
is basically the same as calling

returncode = Popen(*args, **kwargs).wait()
call is just a convenience function. It's implementation in CPython is in subprocess.py:

def call(*popenargs, timeout=None, **kwargs):
"""Run command with arguments.  Wait for command to complete or
timeout, then return the returncode attribute.

The arguments are the same as for the Popen constructor.  Example:

	retcode = call(["ls", "-l"])
	"""
	with Popen(*popenargs, **kwargs) as p:
	    try:
	        return p.wait(timeout=timeout)
	    except:
	        p.kill()
	        p.wait()
	        raise

As you can see, it's a thin wrapper around Popen.

