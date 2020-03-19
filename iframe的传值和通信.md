场景：A系统要引入B域名下的地图页面。A系统需要点击刷新时传值给地图页面，提示要发送请求获取最新数据。  
  
父页面(A系统)192.168.2.111:7000/module/index.html  
子页面(地图)http://192.168.2.111:7016/#/  

父页面通过iframe将子页面嵌进来，然后需要刷新页面时，通过postMessage传值
```
<iframe ref="sayiframe" :src="'http://192.168.2.111:7016/#/?name=123'" frameborder="0"></iframe>

<button @click="iframeReFresh">刷新</button>

methods:{
   iframeReFresh(e){
       this.$refs.sayiframe.contentWindow.postMessage(true, 'http://192.168.2.111:7016/#/')
   }
}
```

子页面通过监听message事件，查看参数，如果是true，则调用接口获取最新地图数据
```
window.addEventListener('message', (e) => {
   if(e.data) this.getMapList()
})
```

上面还有一个值，是name=123，也是传参的一种方法。地图页面则需要定时监听
