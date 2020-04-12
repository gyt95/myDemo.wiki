    // 画布字体模糊的问题
    // canvas这里如果增加style="width:450px;height:300px;"的话，则会模糊。
    // 只能通过canvas.width canvas.height进行设置，证明dom的宽度和画布内部的宽度是有偏差的

    <!-- <div id="box1" class="canvas-box">
      <canvas id="canvas1"></canvas>
    </div> -->    

     this.$nextTick(() => {
        // var t = document.getElementById('box1')
        // if(t){
        //   this.cav = {}
        //   this.cav = document.getElementById('canvas1')
        //   // this.cav.height = t.getBoundingClientRect().height - 20;
        //   // this.cav.width = t.getBoundingClientRect().width - 20;

        //   this.cav.height = '400'
        //   this.cav.width = '450'

        //   let e = this.cav.getContext('2d');
        //   e.clearRect(0,0, this.cav.width, this.cav.height);
        //   e.textAlign = 'center';
        //   e.textBaseline = 'middle';

        //   const font_l = 40, font_s = 18; // 设置字体大小
        //   let isEdit = false;
        //   if(isEdit){

        //   }else{
        //     const half_w = this.cav.width / 2, half_h = this.cav.height / 2;
        //     console.log(this.cav.width, this.cav.height, half_w , half_h)
        //     this.canvasData[0].data.forEach((val, idx) => {
        //         console.log(idx)
        //         var o = parseInt(idx / 2), 
        //             l = idx % 2, 
        //             d = half_h * o + half_h / 2, 
        //             r = l * half_w + half_w / 2;
        //           console.log(o, l, d, r, d - font_s, d + font_s)
        //         e.font = font_l + "px bold webfont";
        //         e.fillStyle = val.color;
        //         e.fillText(val.total, r, d - font_s);
        //         e.font = font_s + "px webfont";
        //         e.fillStyle = "#ffffff";
        //         e.fillText(val.name, r, d + font_s)
        //     })
        //   }
        // }

        // 当详情查看时，则要放大两倍
        var canvas = document.getElementsByTagName('canvas')[0]
        console.log(canvas.width)
        canvas.width = 450  // 如果额外增加，则增加得越多，则字体宽度越小
        canvas.height = 300  //  如果额外增加，则增加得越多，则字体高度越小
        var ctx = canvas.getContext('2d')
        console.log(ctx)
        ctx.textAlign = 'center';
        ctx.textBaseline = 'middle';
        var half_w = canvas.width / 2, half_h = canvas.height / 2;
        this.canvasData[0].data.forEach((v, i) => {
          ctx.font = 40 + 'px bold webfont'
          let x = canvas.width / 2,
              y = canvas.height / 2,
              w = 20,
              h = 20;
          ctx.fillStyle = v.color;
          if(i == 0) ctx.fillText(v.total, x / 2, y / 2)
          if(i == 1) ctx.fillText(v.total, x + 60, y / 2)
          if(i == 2) ctx.fillText(v.total, x / 2, y)
          if(i == 3) ctx.fillText(v.total, x + 60, y)
        })
      })