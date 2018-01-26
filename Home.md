**如遇到swiper中再套swiper，套的swiper无法滚动，不出现滚动条，但切换谷歌设备调试，即出现滚动条的问题，需在套的swiper中observer:true,observeParents:true,这两个配置。<br/>**
### Observer(监视器)<br/>
启动动态检查器(OB/观众/观看者)，当改变swiper的样式（例如隐藏/显示）或者修改swiper的子元素时，自动初始化swiper。
默认false，不开启，可以使用update()方法更新。<br/>
observeParents:将observe应用于Swiper的父元素。当Swiper的父元素变化时，例如window.resize，Swiper更新。