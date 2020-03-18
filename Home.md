Welcome to the myDemo wiki!

2020.3.18

引申的问题：  
1.fs.readFile/writeFile和fs.createReadStream/WriteStream都是IO，有什么区别？已知的是stream可以分块读取和输出，应用场景区别是？    
2.Node.js Streams文件读写操作详解  

====

国内JavaScript库CDN：http://www.bootcdn.cn/  
国外JavaScript库CDN：http://cdnjs.cloudflare.com  
ps cc的蓝湖自动切图插件教程：http://www.ui.cn/detail/283219.html  
蓝湖官网：https://lanhuapp.com/ps/
  
https://babeljs.io/docs/en/learn/
  
https://github.com/vuejs/awesome-vue/blob/master/CONTRIBUTING.md  
  
iconfont使用步骤：
```
1.生成在线链接//fsdfadsfasf.css 

2.拷贝项目下面生成的font-face
@font-face {
    font-family: 'iconfont';
    src: url('iconfont.eot');
    src: url('iconfont.eot?#iefix') format('embedded-opentype'),
    url('iconfont.woff') format('woff'),
    url('iconfont.ttf') format('truetype'),
    url('iconfont.svg#iconfont') format('svg');
}  
将在线链接.css前缀，替换掉所有iconfont

3.定义使用iconfont的样式
.iconfont{
    font-family:"iconfont" !important;
    font-size:16px;font-style:normal;
    -webkit-font-smoothing: antialiased;
    -webkit-text-stroke-width: 0.2px;
    -moz-osx-font-smoothing: grayscale;
}

4.挑选相应图标并获取字体编码，应用于页面
<i class="iconfont">&#x33;</i>

// PS:也可以在里面的使用帮助中找到相关步骤说明
```
    
===================================================  
  
https://segmentfault.com/q/1010000011072835  
  
图片上传的话功能点上会相对比较多总结整理的话

上传图片
新增小图浏览
点击提示可删除原上传图片
    <div class="upload-img-box cf">
        <template v-for="image in uploadList" track-by="$index">
            <div class="upload-img-item-warp" v-on:click="delLoadImage($index)">
                <div class="upload-img-item" style="background:url({{image}}) center center no-repeat"></div>
                <span class="upload-img-del-icon">×</span>
            </div>
        </template>
        <div class="upload-btn">
            <input type="file" class="inp-file" v-change="imageChange" name='file' id='J_file' />
        </div>
    </div>


    var upload = Vue.extend({
        template:"#uploadItem",
        data: { uploadList:[] }, 
        methods:{ 
            delLoadImage:function(index,e){....} 
            imageChange: function(event) {
                  var files = event.target.files || event.dataTransfer.files;
                  if (!files.length) return;
                  for (var i = 0; i < files.length; i++) {
                    this.createImage(files[i]);
                      }
                },
                   createImage: function(file) {
                      var image = new Image();
                      var reader = new FileReader();
                     var vm = this;
                      reader.onload = function(e) {
                           vm.images.push(e.target.result);
                        MXD2_UPLOAD.uploadImg('J_file');
                      };
                          reader.readAsDataURL(file);
                        }
                }
            })
上传图片依然只能使用type[file]按钮进行上传，在其结构上使用事件绑定指令v-change绑定方法，imageChage，通过执行Api FileReader来读取图片并创建，将图片数据保存在result数组中，通过v-for遍历此数组渲染出小图列表，当删除图片时，只需要通过splice切割数组即可以删除该图，同时渲染出当前列表，而且绑定在这个dom结构上的事件也会在删除的同时被销毁。
  
  
  let name = 'panda'
        let obj = {
            name: 'koala',
            getName() {
                return this.name
            }
        }
        let test = obj.getName
        console.log(test()) // 空？为什么不是panda？