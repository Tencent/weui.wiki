Welcome to the WeUI wiki!

### 快速上手

[getting started](https://github.com/Tencent/weui/wiki/getting-started)

[在1.0.0在代码层面上做了哪些改变](https://github.com/Tencent/weui/wiki/%E5%9C%A81.0.0%E5%9C%A8%E4%BB%A3%E7%A0%81%E5%B1%82%E9%9D%A2%E4%B8%8A%E5%81%9A%E4%BA%86%E5%93%AA%E4%BA%9B%E6%94%B9%E5%8F%98)

### CDN

#### WeUI
##### v2.2.0

https://res.wx.qq.com/open/libs/weui/2.2.0/weui.css

https://res.wx.qq.com/open/libs/weui/2.2.0/weui.min.css

##### v2.1.4

https://res.wx.qq.com/open/libs/weui/2.1.4/weui.css

https://res.wx.qq.com/open/libs/weui/2.1.4/weui.min.css


##### v1.1.3

https://res.wx.qq.com/open/libs/weui/1.1.3/weui.css

https://res.wx.qq.com/open/libs/weui/1.1.3/weui.min.css


##### v0.4.3

https://res.wx.qq.com/open/libs/weui/0.4.3/weui.css

https://res.wx.qq.com/open/libs/weui/0.4.3/weui.min.css


### DarkMode 黑暗模式
`WeUI v2.2.0` 增加了对黑暗模式对支持。默认跟随系统，可在`body`添加属性`data-weui-theme`来控制，值为`light`/`dark`。

#### 使用weui变量来开发黑暗模式
```css
.body {
    background-color: var(--weui-BG-0);
}
```
目前提供的色值如下：

![image](https://user-images.githubusercontent.com/2395166/74636174-6d635680-51a2-11ea-9c06-cb19f60505de.png)



### 组件列表
所有组件的预览页：https://weui.io

- actionsheet
[预览](https://weui.io/#actionsheet) [代码](https://github.com/Tencent/weui/blob/master/src/example/fragment/actionsheet.html)
- article
[预览](https://weui.io/#article) [代码](https://github.com/Tencent/weui/blob/master/src/example/fragment/article.html)
- badge
[预览](https://weui.io/#badge) [代码](https://github.com/Tencent/weui/blob/master/src/example/fragment/badge.html)
- button
[预览](https://weui.io/#button) [代码](https://github.com/Tencent/weui/blob/master/src/example/fragment/button.html)
- dialog
[预览](https://weui.io/#dialog) [代码](https://github.com/Tencent/weui/blob/master/src/example/fragment/dialog.html)
- flex
[预览](https://weui.io/#flex) [代码](https://github.com/Tencent/weui/blob/master/src/example/fragment/flex.html)
- footer
[预览](https://weui.io/#footer) [代码](https://github.com/Tencent/weui/blob/master/src/example/fragment/footer.html)
- form
[预览](https://weui.io/#form) [代码](https://github.com/Tencent/weui/blob/master/src/example/fragment/form.html)
- gallery
[预览](https://weui.io/#gallery) [代码](https://github.com/Tencent/weui/blob/master/src/example/fragment/gallery.html)
- grid
[预览](https://weui.io/#grid) [代码](https://github.com/Tencent/weui/blob/master/src/example/fragment/grid.html)
- half-screen-dialog
[预览](https://weui.io/#half-screen-dialog) [代码](https://github.com/Tencent/weui/blob/master/src/example/fragment/half-screen-dialog.html)
- icons
[预览](https://weui.io/#icons) [代码](https://github.com/Tencent/weui/blob/master/src/example/fragment/icons.html)
- list
[预览](https://weui.io/#list) [代码](https://github.com/Tencent/weui/blob/master/src/example/fragment/list.html)
- loadmore
[预览](https://weui.io/#loadmore) [代码](https://github.com/Tencent/weui/blob/master/src/example/fragment/loadmore.html)
- msg_success
[预览](https://weui.io/#msg_success) [代码](https://github.com/Tencent/weui/blob/master/src/example/fragment/msg_success.html)
- msg_text
[预览](https://weui.io/#msg_text) [代码](https://github.com/Tencent/weui/blob/master/src/example/fragment/msg_text.html)
- msg_text_primary
[预览](https://weui.io/#msg_text_primary) [代码](https://github.com/Tencent/weui/blob/master/src/example/fragment/msg_text_primary.html)
- msg_warn
[预览](https://weui.io/#msg_warn) [代码](https://github.com/Tencent/weui/blob/master/src/example/fragment/msg_warn.html)
- navbar
[预览](https://weui.io/#navbar) [代码](https://github.com/Tencent/weui/blob/master/src/example/fragment/navbar.html)
- panel
[预览](https://weui.io/#panel) [代码](https://github.com/Tencent/weui/blob/master/src/example/fragment/panel.html)
- picker
[预览](https://weui.io/#picker) [代码](https://github.com/Tencent/weui/blob/master/src/example/fragment/picker.html)
- preview
[预览](https://weui.io/#preview) [代码](https://github.com/Tencent/weui/blob/master/src/example/fragment/preview.html)
- progress
[预览](https://weui.io/#progress) [代码](https://github.com/Tencent/weui/blob/master/src/example/fragment/progress.html)
- searchbar
[预览](https://weui.io/#searchbar) [代码](https://github.com/Tencent/weui/blob/master/src/example/fragment/searchbar.html)
- slider
[预览](https://weui.io/#slider) [代码](https://github.com/Tencent/weui/blob/master/src/example/fragment/slider.html)
- tabbar
[预览](https://weui.io/#tabbar) [代码](https://github.com/Tencent/weui/blob/master/src/example/fragment/tabbar.html)
- toast
[预览](https://weui.io/#toast) [代码](https://github.com/Tencent/weui/blob/master/src/example/fragment/toast.html)
- uploader
[预览](https://weui.io/#uploader) [代码](https://github.com/Tencent/weui/blob/master/src/example/fragment/uploader.html)


### 开发

[运行项目](https://github.com/Tencent/weui/wiki/Develop)

### vConsole 调试工具

[vConsole](https://github.com/WechatFE/vConsole)

### 第三方扩展

[第三方扩展](https://github.com/Tencent/weui/wiki/Extension)

### 案例

[诗词文学](https://github.com/Tencent/weui/wiki/Cases#%E8%AF%97%E8%AF%8D%E6%96%87%E5%AD%A6)

[TODO](https://github.com/progrape/todo)

[https://weui.io/example](https://weui.io/example)


### 微信 JSSDK

[微信 JS-SDK 说明文档](http://mp.weixin.qq.com/wiki?t=resource/res_main&id=mp1421141115&token=&lang=zh_CN)

### 微信 Web开发者工具

[微信 Web开发者工具](http://mp.weixin.qq.com/wiki?t=resource/res_main&id=mp1455784140)


### FAQ

[FAQ](https://github.com/Tencent/weui/wiki/FAQ)
