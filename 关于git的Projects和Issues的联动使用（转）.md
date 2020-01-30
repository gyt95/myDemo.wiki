（转）  
  
用Github写博客是怎样的体验在日常工作中，难免需要记录一些笔记、学习心得在Blog里，作为个人学习、找工作或交友时的项目展示。目前大家常用的有CSDN、简书等等，但是这些网站的界面广告繁多，也不是完全为技术交流准备的，所以很多编程者选择自己搭建Blog。前一段时间非常流行hexo+GitHub搭建个人博客，但这种做法偏向于技术流。作为更专注于内容本身的意识流喵君，教你如何使用GitHub自有的project和issue实现Blog功能。创建Repository首先还是登录GitHub网站，创建一个repository作为博客基地，给它起名（Name）并添加描述（Description）:
  
<img src="https://pic2.zhimg.com/50/v2-acacc604947f0301594f54adc8210dad_hd.jpg" data-caption="" data-size="normal" data-rawwidth="548" data-rawheight="254" data-default-watermark-src="https://pic3.zhimg.com/50/v2-3e5c41a060abfdca8256e3631776d6c0_hd.jpg" class="origin_image zh-lightbox-thumb" width="548" data-original="https://pic2.zhimg.com/v2-acacc604947f0301594f54adc8210dad_r.jpg"/>
  
创建Project 然后进入刚刚创建的Repository，选择上面的Projects，然后点击Create a project。这里project，大家可以理解为一个大框架的分类：  
 <img src="https://pic4.zhimg.com/50/v2-cc0722a38cc6d91547ccb8ffa5cdb760_hd.jpg" data-caption="" data-size="normal" data-rawwidth="548" data-rawheight="271" data-default-watermark-src="https://pic1.zhimg.com/50/v2-ba93042ca866e6b1b94a8f8772bb278d_hd.jpg" class="origin_image zh-lightbox-thumb" width="548" data-original="https://pic4.zhimg.com/v2-cc0722a38cc6d91547ccb8ffa5cdb760_r.jpg"/>
  
填写好名字，描述，比如我想写的是名为“Python学习之路”的笔记，然后点击Create project：  
<img src="https://pic3.zhimg.com/50/v2-75c1a1d70272d70a1550928eab1e5d44_hd.jpg" data-caption="" data-size="normal" data-rawwidth="548" data-rawheight="363" data-default-watermark-src="https://pic2.zhimg.com/50/v2-4f53fcaf500e5f4832ce6042abb92a98_hd.jpg" class="origin_image zh-lightbox-thumb" width="548" data-original="https://pic3.zhimg.com/v2-75c1a1d70272d70a1550928eab1e5d44_r.jpg"/>
  
新的project内没有内容。需要根据自己的个人需求创建column（博客的分类），这里本喵创建了三个，分别是Python基础、Pandas和Matplotlib：
  
<img src="https://pic4.zhimg.com/50/v2-5e5c97eb78ca8a24840c55592a4f554b_hd.jpg" data-caption="" data-size="normal" data-rawwidth="548" data-rawheight="198" data-default-watermark-src="https://pic3.zhimg.com/50/v2-5bb8e63d6b031f8715f53ff12d86afdf_hd.jpg" class="origin_image zh-lightbox-thumb" width="548" data-original="https://pic4.zhimg.com/v2-5e5c97eb78ca8a24840c55592a4f554b_r.jpg"/><img src="https://pic2.zhimg.com/50/v2-2701af3df82244e820dedbe10a428688_hd.jpg" data-caption="" data-size="normal" data-rawwidth="461" data-rawheight="320" data-default-watermark-src="https://pic1.zhimg.com/50/v2-fde392b50fda1159d48abd98efefb1f0_hd.jpg" class="origin_image zh-lightbox-thumb" width="461" data-original="https://pic2.zhimg.com/v2-2701af3df82244e820dedbe10a428688_r.jpg"/><img src="https://pic4.zhimg.com/50/v2-02477036165056870d61fd4055843f3e_hd.jpg" data-caption="" data-size="normal" data-rawwidth="548" data-rawheight="231" data-default-watermark-src="https://pic3.zhimg.com/50/v2-d72ff509a1a2f51848efb96788e16795_hd.jpg" class="origin_image zh-lightbox-thumb" width="548" data-original="https://pic4.zhimg.com/v2-02477036165056870d61fd4055843f3e_r.jpg"/>
  
创建issueissue最初的功能是用来追踪各种想法，增强功能，任务，bug，收集反馈和报告。而对于我们构建的blog来说，issue就是我们写文章的地方，通过labels给文件打标签或者关键词。来到issue界面，我们可以先设置labels：  
<img src="https://pic1.zhimg.com/50/v2-50c8955c5a3326a2d87e49a22b24820c_hd.jpg" data-caption="" data-size="normal" data-rawwidth="548" data-rawheight="259" data-default-watermark-src="https://pic3.zhimg.com/50/v2-9b55d91da5b82aee90be3f6bc8820080_hd.jpg" class="origin_image zh-lightbox-thumb" width="548" data-original="https://pic1.zhimg.com/v2-50c8955c5a3326a2d87e49a22b24820c_r.jpg"/>
  
labels有默认自带的，也可以自定义labels，填写好名字和描述，点击Create label。这里本喵创建的是“心得”，并给出了一句描述，说明我的博客里会有标签为“心得”的各种内容：  
<img src="https://pic1.zhimg.com/50/v2-e3b61eeab8f3035ca49f186a0a1833d3_hd.jpg" data-caption="" data-size="normal" data-rawwidth="548" data-rawheight="291" data-default-watermark-src="https://pic4.zhimg.com/50/v2-d247b45d76666fa78bc376f72e740f70_hd.jpg" class="origin_image zh-lightbox-thumb" width="548" data-original="https://pic1.zhimg.com/v2-e3b61eeab8f3035ca49f186a0a1833d3_r.jpg"/>
  
回到issue，点击New issue就可以开始写我们的第一篇博客啦  
<img src="https://pic2.zhimg.com/50/v2-985fc50b9b249b28cea3f56a2c2c5641_hd.jpg" data-caption="" data-size="normal" data-rawwidth="548" data-rawheight="263" data-default-watermark-src="https://pic3.zhimg.com/50/v2-baa9807ca38712b6f105b75fda306ad3_hd.jpg" class="origin_image zh-lightbox-thumb" width="548" data-original="https://pic2.zhimg.com/v2-985fc50b9b249b28cea3f56a2c2c5641_r.jpg"/>
  
issue的编写支持Markdown语法，非常方便。写好了我们的第一篇博客之后，需要在右边选择对应的labels，表明这篇博客的主题。然后选择将博客放到刚刚创建的“Python学习之路”project里，然后点击Submit new issue。  
<img src="https://pic4.zhimg.com/50/v2-2ae80b454b5fceb611baf688bafa95a1_hd.jpg" data-caption="" data-size="normal" data-rawwidth="548" data-rawheight="378" data-default-watermark-src="https://pic4.zhimg.com/50/v2-68eec34ac98d3b99943275193ec5ac64_hd.jpg" class="origin_image zh-lightbox-thumb" width="548" data-original="https://pic4.zhimg.com/v2-2ae80b454b5fceb611baf688bafa95a1_r.jpg"/>
  
添加cards 这个时候，回到project：  
<img src="https://pic4.zhimg.com/50/v2-181859f3f024a7a5255d354fd6d857f4_hd.jpg" data-caption="" data-size="normal" data-rawwidth="548" data-rawheight="180" data-default-watermark-src="https://pic3.zhimg.com/50/v2-c7e5396c09899217c5a19411ba19784f_hd.jpg" class="origin_image zh-lightbox-thumb" width="548" data-original="https://pic4.zhimg.com/v2-181859f3f024a7a5255d354fd6d857f4_r.jpg"/>
  
点击进入我们的project，可以发现右上角的Add card出现了蓝点的提示，我们点击进入，就可以发现我们刚刚写完的博客：  
<img src="https://pic3.zhimg.com/50/v2-3083285518919da9bcbf57ee126b9e38_hd.jpg" data-caption="" data-size="normal" data-rawwidth="548" data-rawheight="233" data-default-watermark-src="https://pic2.zhimg.com/50/v2-b79695a248421774d17fd4b71359a420_hd.jpg" class="origin_image zh-lightbox-thumb" width="548" data-original="https://pic3.zhimg.com/v2-3083285518919da9bcbf57ee126b9e38_r.jpg"/><img src="https://pic1.zhimg.com/50/v2-0486ce711440ec9c36c11d462afe666f_hd.jpg" data-caption="" data-size="normal" data-rawwidth="548" data-rawheight="234" data-default-watermark-src="https://pic1.zhimg.com/50/v2-bfca90aaf60bf7379e674019289b2ff4_hd.jpg" class="origin_image zh-lightbox-thumb" width="548" data-original="https://pic1.zhimg.com/v2-0486ce711440ec9c36c11d462afe666f_r.jpg"/>
  
我们可以直接把它拖拽到其中一个列（column）上，点击这个卡片，在右边还会显示博客的预览。直接点击Go to issue for full details，就可以浏览刚刚的大作了：  
<img src="https://pic3.zhimg.com/50/v2-5ec8ddddab6dddb84ed898694c80d1d5_hd.jpg" data-caption="" data-size="normal" data-rawwidth="548" data-rawheight="261" data-default-watermark-src="https://pic2.zhimg.com/50/v2-a14ede824a41fc8847e821b3c762a9da_hd.jpg" class="origin_image zh-lightbox-thumb" width="548" data-original="https://pic3.zhimg.com/v2-5ec8ddddab6dddb84ed898694c80d1d5_r.jpg"/><img src="https://pic2.zhimg.com/50/v2-7a3543edc042227f80204ca9a8262b88_hd.jpg" data-caption="" data-size="normal" data-rawwidth="548" data-rawheight="592" data-default-watermark-src="https://pic3.zhimg.com/50/v2-0264bdd52e7278f52250a7d84a1dac2a_hd.jpg" class="origin_image zh-lightbox-thumb" width="548" data-original="https://pic2.zhimg.com/v2-7a3543edc042227f80204ca9a8262b88_r.jpg"/> 
  
创建contents 一个没有目录的博客是木有灵魂的，如何添加呢？回到code，我们可以修改README自述文档来添加目录：  
<img src="https://pic4.zhimg.com/50/v2-3e2f73f75b56f52bc08f807562c06436_hd.jpg" data-caption="" data-size="normal" data-rawwidth="548" data-rawheight="298" data-default-watermark-src="https://pic1.zhimg.com/50/v2-b4661fc136dcba6275e4b90bb1b12c37_hd.jpg" class="origin_image zh-lightbox-thumb" width="548" data-original="https://pic4.zhimg.com/v2-3e2f73f75b56f52bc08f807562c06436_r.jpg"/>
  
在README里加入我们刚刚新建的project的超链接，这样就创建好了一个带有文章链接的目录：  
<img src="https://pic1.zhimg.com/50/v2-93f279702a710ee6a6a8fbf65513df7f_hd.jpg" data-caption="" data-size="normal" data-rawwidth="548" data-rawheight="182" data-default-watermark-src="https://pic3.zhimg.com/50/v2-ac46e52c530c7b1302def62684984718_hd.jpg" class="origin_image zh-lightbox-thumb" width="548" data-original="https://pic1.zhimg.com/v2-93f279702a710ee6a6a8fbf65513df7f_r.jpg"/>
  
预览一下，如果觉得没有问题，就点击Commit changes  
<img src="https://pic1.zhimg.com/50/v2-1bed9b51db999cd800509770cba731a3_hd.jpg" data-caption="" data-size="normal" data-rawwidth="548" data-rawheight="408" data-default-watermark-src="https://pic1.zhimg.com/50/v2-3955d3bf3015cf8f1d886960596a83cf_hd.jpg" class="origin_image zh-lightbox-thumb" width="548" data-original="https://pic1.zhimg.com/v2-1bed9b51db999cd800509770cba731a3_r.jpg"/>
  
deng deng~ 这样我们的blog就完成了，我们可以创建更多的project和issue来丰富blog，管理代码的同时记录自己学习的每一步，在知识的海洋里翻滚~  
<img src="https://pic3.zhimg.com/50/v2-440fd54843cb95b7519972b034a310fa_hd.jpg" data-caption="" data-size="normal" data-rawwidth="548" data-rawheight="232" data-default-watermark-src="https://pic4.zhimg.com/50/v2-f8048059466ba4ac0acbfb0f5c55ae87_hd.jpg" class="origin_image zh-lightbox-thumb" width="548" data-original="https://pic3.zhimg.com/v2-440fd54843cb95b7519972b034a310fa_r.jpg"/>
  
  
作者：团学社-大鹏  
链接：https://www.zhihu.com/question/21248859/answer/923839935  
来源：知乎  
著作权归作者所有。商业转载请联系作者获得授权，非商业转载请注明出处。  