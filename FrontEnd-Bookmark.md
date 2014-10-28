## 跨浏览兼容
[inline-block 前世今生](http://ued.taobao.org/blog/2012/08/inline-block/)  
[那些年我们一起清除过的浮动](http://www.iyunlu.com/view/css-xhtml/55.html)  
[CSS3 transition规范的实际使用经验](http://isux.tencent.com/css3-transition.html)  
[CSS盒子模型](http://css-tricks.com/box-sizing/)
[CSS browser hacks](http://browserhacks.com/)

===

+ [跨浏览器兼容性总结](http://qq704855854.blog.163.com/blog/static/191118355201452652454954/)  
 + 浏览器兼容性测试工具
   + [browsers](https://spoon.net/browsers/)

 + CSS重置或正规化 
   + [Normalize.css](http://necolas.github.com/normalize.css/)

 + CSS Hack
   + [Selecotr Hack](https://github.com/huguangju/wiki/wiki/CSS-Selector-Hack)
   + [DIV+CSS浏览器兼容说明](http://mozilla.com.cn/post/21689/)

 + 让你的基本布局可以在IE中运行  

   > 在添加复杂的布置，压缩边界，z-index技巧或是其他高级的布局技巧，可以先看看IE中的布局。将容器中的模拟边界或其他基本页面要素抛出，确定在其他浏览器中看上去都一样。
   或许可使用间隙属性或布置来替换边距。或许可避免滥用浮动属性。又或者可添加 ```overflow: hidden``` 或是给要素一个布局，来确保背景效果预期效果一样。

 + [Firefox和IE的CSS兼容性问题](http://meditic.com/firefox%E5%92%8Cie%E7%9A%84css%E5%85%BC%E5%AE%B9%E6%80%A7%E9%97%AE%E9%A2%98%E6%BC%AB%E8%B0%88/)
   + 设置最小高度：min-height 
    
      > 对于某些内容可变的层（比如用户评论），我们希望它有个最小的高度（比如30px）；同时又希望在内容比较多的时候，层的高度能自动撑开，也就是要求 ```height: auto``` 。这时候就可以设置css的min-height属性。min-height在Firefox里有效，但IE无法识别。可以使用下面这个解决方案：  
      >> ```css .div_class{min-height:30px;height:auto !important;height:30px;} ```  
     
      > “**!important**” 是个非常好用的东西，比如padding属性就是一个例子:
      >> 假设这样一个层：  
        ```.div_name {width:100px;padding:10px;}```  
        在IE里面，层的宽度是100px，四周的余空为10px；但是对于Firefox，层的宽度变成了100px+10px+10px=120px，对于宽度敏感的设计来说，整个就混乱了。怎么办呢？还是求助于“!important”吧。只要这样写就可以了：  
        ```.div_name {width:80px !important;width:100px;padding:10px;}```  
        因为80+10+10=100。正好让宽度 变成100px。  

      > 边框宽度:
      >> 有时候，我们给一个层加上边框 ，在Firefox里面也会出现宽度增加的情况，比如：  
         ```.div_name {width:100px;padding:10px;border:2px solid #ccc;}```  
         上面这个层，在Firefox里面的实际宽度等于100+10+10+2+2=124px，因为边框也会增加宽度。怎么办呢，还是靠“!important”，这样写就可以了：  
         ```.div_name {width:76px !important;width:100px;padding:10px;border:2px solid #ccc;}```

   + 图片默认有间距
     > 几个img标签放在一起的时候，有些浏览器会有默认的间距，加了问题一中提到的通配符也不起作用。  
       解决方案：使用float属性为img布局。  
       备注：因为img标签是行内属性标签，所以只要不超出容器宽度，img标签都会排在一行里，但是部分浏览器的img标签之间会有个间距。去掉这个间距使用float是正道。  

   + CSS透明
     + [兼容多浏览器的CSS背景透明](http://mozilla.com.cn/post/21688/)  
        
         ```css
         .transparent{
           filter:alpha(opacity=60); /*支持 IE 浏览器*/
           -moz-opacity:0.6; /*支持 FireFox 浏览器*/
           opacity:0.6; /*支持 Chrome, Opera, Safari 等浏览器*/
         }
         ```
         
 
   + FLOAT闭合（clearing float）

     > 网页在某些浏览器上显示错位很多时候都是因为使用了float浮动而没有真正闭合，这也是div无法自适应高度的一个原因。如果父div没有设float而其子div却设了float的话,父div无法包住整个子DIV，这种情况一般出现在一个父DIV下包含多个子DIV。解决办法：  
     >> 1.给父DIV也设上float;  
        2.在所有子DIV后新加一个空DIV（目前Ext是这么做的），比如：  

         ```html
        .parent{width:100px;}
        .son1{float:left;width:20px;}
        .son2{float:left;width:80px;}
        .clear{clear:both;margin:0;parding0;height:0px;font-size:0px;}

        <div class="parent">
          <div class="son1"></div>
          <div class="son2"></div>
          <div class="clear"></div>
        </div>
        ```

   + 万能 float 闭合
    > 将以下代码加入Global CSS 中，给需要闭合的div加上 class="clearfix" 即可，屡试不爽。  

      ```css
      <style>
/* Clear Fix */
.clearfix:after {content:".";display:block;height:0;clear:both;visibility:hidden;}
.clearfix {display:inline-block;}
/* Hide from IE Mac \*/
.clearfix {display:block;}
/* End hide from IE Mac */
/* end of clearfix */
</style>
      ```  
      ```:after```（伪对象）,设置在对象后发生的内容，通常和content配合使用，IE不支持此伪对象，非Ie 浏览器支持，所以并不影响到IE/WIN浏览器。这种的最麻烦。  

   + **overflow:auto**
     只要在父DIV的CSS中加上overflow:auto就搞定。举例：  

     ```css
     .parent{width:100px;overflow:auto}
     .son1{float:left;width:20px;}
     .son2{float:left;width:80px;}
     ``` 

     <div class="parent">
       <div class="son1"></div>  
       <div class="son2"></div>
     </div>
     
   + 截字省略号  

     ```css 
     .hh {-o-text-overflow:ellipsis;text-overflow:ellipsis;white-space:nowrap;overflow:hidden;} 
     ```  

     > 这个是在越出长度后会自行的截掉多出部分的文字，并以省略号结尾。技术是好技术，很多人都喜欢乱用，但注意Firefox并不支持。
     >> 兼容FF的写法：  

	  ```html
	  <pre><div><p><span>截字省略号</span><p></div></pre>

	  div{
	    width:200px;/*容器的基本定义*/
 	    height:200px;background-color:#eee;
	  }
	  ```  

	  ```css
	  /* IE下的样式 */ 
	  p span{display: block;
	    width:200px;/*对宽度的定义,根据情况修改*/
	    overflow: hidden;white-space: nowrap;text-overflow: ellipsis;
	  }
	  /* FF 下的样式 */ 
	  p{clear:both;}
	  p span{float:left;
	   max-width:175px;   /*IE不能解释该属性，而FF可以*/
	  }
	  p:after{content:"...";}
	  ```

          原理是，外围元素之所以不能很好的延伸，问题出在了overflow上，因为overflow不可见（见W3C的解释）。  
          现在只要将给外围元素添 加一个"overflow:auto"，就可以解决问题，结果是除了IE，真的可以解决。  
          下来就要解决IE的问题了，再加上"_height:1%"，这个问题就完全解决了。
          我试了一下，其实不加"_height:1%"在IE下也行，留着吧。  
          <meta http-equiv="x-ua-compatible" content="ie=7" /> 
          页面加上这句就可以让页面兼容IE7了

   + **cursor:hand** 和 **cursor:pointer** 
     > firefox不支持hand，但ie支持pointer  
       解决方法：统一使用pointer

   + [FireFox下文本框/域百分比padding bug解决](http://www.zhangxinxu.com/wordpress/2012/11/firefox-input-textarea-percent-padding-bug-fixed/)
     > 在流体布局控，经常会遇到文本框以及文本域宽度100%自适应显示的情况。



---

## CSS
[CSS3 UI Lib](http://css3lib.alloyteam.com/)  
> [The Wonder of waypoints](http://css3lib.alloyteam.com/uilib/menu_nav/demo18/index.html)  
  [strolljs-CSS3 Scroll Effects](http://css3lib.alloyteam.com/uilib/scrollbar/strolljs/index.html)  
  [Scrollbar Visibility with jScrollPane](http://css3lib.alloyteam.com/uilib/scrollbar/demo1/index.html)  
  [Apple's scroll bar](http://css3lib.alloyteam.com/uilib/scrollbar/demo2/index.html)
  [Css3 jQuery style menu](http://css3lib.alloyteam.com/uilib/tab/demo2/index.html)  
  [Tabbed content with jQuery](http://css3lib.alloyteam.com/#tab/demo4)  
  [Swatch Book with CSS3 & jQuery](http://css3lib.alloyteam.com/uilib/turnpage/SwatchBook/index.html)  
  [jPaginate](http://css3lib.alloyteam.com/uilib/turnpage/demo1/index.html)  
  [moleskin notebook with JQuery Booklet](http://css3lib.alloyteam.com/uilib/turnpage/demo2/index.html)  
  [box turn](http://css3lib.alloyteam.com/uilib/turnpage/demo3/index.html)  

## JS
[用AOP改善Javascript代码](http://www.alloyteam.com/2013/08/yong-aop-gai-shan-javascript-dai-ma/)  
[JavaScript中有趣的反柯里化技术](http://www.alloyteam.com/2013/08/javascript-zhong-you-qu-di-fan-ke-li-hua-ji-shu/)  

## 设计
[IOS8人机界面指南（一）](http://isux.tencent.com/ios8-human-interface-guidelines.html)  
[字体与产品气质](http://isux.tencent.com/type-and-product.html)  

## Tips
[chrome developer tool 调试技巧](http://ued.taobao.org/blog/2012/06/debug-with-chrome-dev-tool/)  
[如何高效地管理网站静态资源](http://fex.baidu.com/blog/2014/04/fis-static-resource-management/)  
[前端工程与性能优化](http://fex.baidu.com/blog/2014/03/fis-optimize/)  
[可以从CSS框架中借鉴到什么](http://isux.tencent.com/css-framework.html)  
[用CSS和第三方前端库来提升图片浏览体验](http://www.alloyteam.com/2013/12/css-and-third-party-libraries-used-to-improve-image-browsing-experience/)

---

>参考：
>>[鑫空间 鑫生活](http://www.zhangxinxu.com/wordpress/)  
  [百度FEX](http://fex.baidu.com/)  
  [腾讯ISUX](http://isux.tencent.com/)  
  [AlloyDesigner](http://alloyteam.github.io/AlloyDesigner/)  
  [跨浏览器开发必备知识库](http://subject.csdn.net/w3help/)
  