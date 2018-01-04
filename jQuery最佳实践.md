### 缓存变量
DOM遍历是昂贵的，尽量缓存那些需要重用的元素。
```
// bad
h = $('#element').height();
$('#element').css('height',h-20);

// good
$element = $('#element');
h = $element.height();
$element.css('height',h-20);
```

### 避免全局变量
jQuery与javascript一样，一般来说,最好确保你的变量在函数作用域内。
```
// bad
$element = $('#element');
h = $element.height();
$element.css('height',h-20);

// good
var $element = $('#element'),
    h = $element.height();
$element.css('height',h-20);
```

### 匈牙利命名法
变量前加$，便于识别出jQuery对象
```
// bad
var first = $('#first'),
    second = $('#second'),
    value = $first.val();

// good
var $first = $('#first'),
    $second = $('#second'),
    value = $first.val();
```
### 使用var链（单var模式）
**其实就是上面写的那样。**
将多条var语句合并为一条语句，我建议将未赋值的变量放到后面。
```
// bad
var $first = $('#first');
var $second = $('#second');
var value = $first.val();
var k = 3;
var cookiestring = 'SOMECOOKIESPLEASE';
var i;
var j;
var myArray = {};

// good
var
  $first = $('#first'),
  $second = $('#second'),
  value = $first.val(),
  k = 3,
  cookiestring = 'SOMECOOKIESPLEASE',
  i,
  j,
  myArray = {};
```

### on('click')代替click()
```
// bad
$first.click(function(){
    $first.css('border','1px solid red');
    $first.css('color','blue');
});
$first.hover(function(){
    $first.css('border','1px solid red');
})

// good
$first.on('click',function(){
    $first.css('border','1px solid red');
    $first.css('color','blue');
})
$first.on('hover',function(){
    $first.css('border','1px solid red');
})
```

### 精简JS
```
// bad
$first.click(function(){
    $first.css('border','1px solid red');
    $first.css('color','blue');
});

// good
$first.on('click',function(){
    $first.css({
        'border':'1px solid red',
        'color':'blue'
    });
});
```

### 链式操作，并通过添加缩进、换行维持代码可读性
```
// bad
$second.html(value);
$second.on('click',function(){
    alert('hello everybody');
}).fadeIn('slow').animate({height:'120px'},500);

// good
$second.html(value);
$second
    .on('click',function(){ alert('hello everybody');})
    .fadeIn('slow')
    .animate({height:'120px'},500);
```

### 选择短路求值
短路求值是一个从左到右求值的表达式，用 &&（逻辑与）或 || （逻辑或）操作符。
```
// bad
function initVar($myVar) {
    if(!$myVar) {
        $myVar = $('#selector');
    }
}

// good
function initVar($myVar) {
    $myVar = $myVar || $('#selector');
}
```

### 繁重的操作中分离元素
如果你打算对DOM元素做大量操作（连续设置多个属性或css样式），建议首先分离元素然后在添加。
```
// bad
var
    $container = $("#container"),
    $containerLi = $("#container li"),
    $element = null;
$element = $containerLi.first();
//... 许多复杂的操作

// better
var
    $container = $("#container"),
    $containerLi = $container.find("li"),
    $element = null;
$element = $containerLi.first().detach();
//... 许多复杂的操作
$container.append($element);
```

### 熟记技巧
你可能对使用jQuery中的方法缺少经验，一定要查看的文档，可能会有一个更好或更快的方法来使用它。
```
// 糟糕
$('#id').data(key,value);

// 建议 (高效)
$.data('#id',key,value);
```

### 使用子查询缓存的父元素
正如前面所提到的，DOM遍历是一项昂贵的操作。典型做法是缓存父元素并在选择子元素时重用这些缓存元素。
```
// 糟糕
var
    $container = $('#container'),
    $containerLi = $('#container li'),
    $containerLiSpan = $('#container li span');

// 建议 (高效)
var
    $container = $('#container '),
    $containerLi = $container.find('li'),
    $containerLiSpan= $containerLi.find('span');
```

