#mapv分析：(API解读)#
##一、Common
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
###1.4 inherits：
参数：subClass,supperClass<br/>
功能：原型链继承
###1.5 addCssByStyle：
参数：cssString--css样式代码<br/>
功能：向页面动态写入css样式
###1.6 getGeoCenter:
参数：geo--带地理信息(经纬度)的数组如：[[120.34324,29.2342],[121.41432,29.342]...]<br/>
功能：获取地理位置的几何中心点
###1.7 getPixelRatio：
参数：context<br/>
功能：获取(设置)设备浏览器的window.devicePixelRatio(目标设备选择几个像素点去渲染图片的一个像素点)
##2 MVCObject类：
<p>
MVCObject类是mapv的核心类，它实现了mapv数据(对象)绑定，动态获取(设置属性)等特性。
</p>  
###2.1 set:
参数：key,value<br/>
功能：动态设置属性并更新到页面上
###2.2 get:
参数:key<br/>
功能:从依赖链中获取对应key的值
###2.3 notify:
参数:key<br/>
功能:手动触发对应key的事件传播
###2.4 setValues:
参数:values<br/>
功能:为对象动态设置多个属性
###2.5 setOptions:
同2.4
###2.6 bindTo:
参数:key(当前对象上的key),target(目标对象),targetKey(目标对象上的key),noNotify(是否触发)<br/>
功能:将当前对象上的一个key与目标对象的targetKey建立监听和广播关系
###2.7 unbind:
参数:key<br/>
功能:解除当前对象上key与目标对象的监听
###2.8 unbindAll:
功能:解除当前对象上所有与目标对象的监听
###2.9 initOptions:
参数:options<br/>
功能:初始化options选项
##3 Class类:
<p>
该类主要定义了事件的事件的监听器,移除事件和派发事件
</p>
###3.1 addEventListener:
参数:type(事件类型),handler(事件处理器)<br/>
功能:添加自定义事件和对应的处理函数
###3.2 removeEventListener:
参数:type,handler(同3.1)<br/>
功能:移除自定义事件和对应的处理函数
###3.3 dispatchEvent:
参数:type,handler(同3.1)<br>
功能:派发自定义事件,使绑定到事件上的函数都触发







