#mapv分析：#
##1 util 工具类
###1.1 isPlainObject:
  参数：obj</br>
  功能：判断一个对象是否是常规的对象，即不是dom,或者含有构造函数的对象，一般是我们new 出来的或者是通过{}造出来的对象
###1.2 extend: 
  参数：destination,source
  功能：可以实现一个对象的浅复制或拓展目标对象
###1.3 copy：
  参数：obj<br/>
  功能：浅copy一个对象
###1.4 inherits