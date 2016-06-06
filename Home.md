#mapv分析：(API解读)#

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
参数：key,value
功能：动态设置属性并更新到页面上

