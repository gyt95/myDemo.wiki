[原生js与jQuery之间语法转换](http://youmightnotneedjquery.com/)

偶尔忘记就回来查查~  

技巧：  
[应该知道的jquery 细节](http://www.jqhtml.com/6408.html)
   
  
#### jQuery的eq(0)和get(0)区别：
  
eq(0)返回jQuery对象，能调用jQuery方法，get(0)返回的是js对象，无法调用jQuery方法。  
```
$('p').eq(0).css('color');
$('p').get(0).style.color;
```

#### jQuery的attr()和prop()区别： 
具有 true 和 false 两个属性的属性，如 checked, selected 或者 disabled 使用prop()，其他的使用 attr()，具体见下表：
![](http://wenzhixin.net.cn/posts/2013/05/24/attr_prop.png)