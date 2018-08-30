[原生js与jQuery之间语法转换](http://youmightnotneedjquery.com/)

偶尔忘记就回来查查~  

技巧：  
[应该知道的jquery 细节](http://www.jqhtml.com/6408.html)
   
#### jQuery个别API
```
$(selector).parent()  找上一级父元素  
$(selector).parents() 向上找，找到所有符合的父元素  
$(selector).children() 下一级孩子元素，不包括子孙节点  
$(selector).find() 向下一直找，返回所有符合的元素（孩子/子孙）  
即$('p').find('span')相当于$('p span')，所以如果用find()的话，一般还要结合eq(x)来指定第几个子元素，才等同于children()效果  
  
其他  
$(selector).prev() 返回上一个兄弟节点  
$(selector).next() 返回下一个兄弟节点  
$(selector).siblings()，返回兄弟姐妹节点，不分前后  
  
prevAll()和nextAll()很少用到，就是上/下一个所有兄弟节点  
    
```
#### jQuery的eq(0)和get(0)区别：
  
eq(0)返回jQuery对象，能调用jQuery方法，get(0)返回的是js对象，无法调用jQuery方法。  
```
$('p').eq(0).css('color');
$('p').get(0).style.color;
```

#### jQuery的attr()和prop()区别： 
具有 true 和 false 两个属性的属性，如 checked, selected 或者 disabled 使用prop()，其他的使用 attr()，具体见下表：
![](http://wenzhixin.net.cn/posts/2013/05/24/attr_prop.png)