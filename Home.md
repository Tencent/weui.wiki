Welcome to the WeUI wiki!

### 快速上手

[getting started](https://github.com/Tencent/weui/wiki/getting-started)

[在1.0.0在代码层面上做了哪些改变](https://github.com/Tencent/weui/wiki/%E5%9C%A81.0.0%E5%9C%A8%E4%BB%A3%E7%A0%81%E5%B1%82%E9%9D%A2%E4%B8%8A%E5%81%9A%E4%BA%86%E5%93%AA%E4%BA%9B%E6%94%B9%E5%8F%98)

### CDN

##### v2.3.0

https://res.wx.qq.com/open/libs/weui/2.3.0/weui.css

https://res.wx.qq.com/open/libs/weui/2.3.0/weui.min.css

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
[预览](https://weui.io/#actionsheet) [代码](https://github.com/Tencent/weui/blob/master/src/example/actionsheet/actionsheet.html)
- article
[预览](https://weui.io/#article) [代码](https://github.com/Tencent/weui/blob/master/src/example/article/article.html)
- badge
[预览](https://weui.io/#badge) [代码](https://github.com/Tencent/weui/blob/master/src/example/badge/badge.html)
- button
[预览](https://weui.io/#button) [代码](https://github.com/Tencent/weui/blob/master/src/example/button/button.html)
- dialog
[预览](https://weui.io/#dialog) [代码](https://github.com/Tencent/weui/blob/master/src/example/dialog/dialog.html)
- flex
[预览](https://weui.io/#flex) [代码](https://github.com/Tencent/weui/blob/master/src/example/flex/flex.html)
- footer
[预览](https://weui.io/#footer) [代码](https://github.com/Tencent/weui/blob/master/src/example/footer/footer.html)
- form 表单结构
[预览](https://weui.io/#form_page) [代码](https://github.com/Tencent/weui/blob/master/src/example/form/form_page.html)
- form 输入框状态
[预览](https://weui.io/#form_input_status) [代码](https://github.com/Tencent/weui/blob/master/src/example/form/form_input_status.html)
- form 验证码
[预览](https://weui.io/#form_vcode) [代码](https://github.com/Tencent/weui/blob/master/src/example/form/form_vcode.html)
- form 复选框
[预览](https://weui.io/#form_checkbox) [代码](https://github.com/Tencent/weui/blob/master/src/example/form/form_checkbox.html)
- form 单选框
[预览](https://weui.io/#form_radio) [代码](https://github.com/Tencent/weui/blob/master/src/example/form/form_radio.html)
- form 开关
[预览](https://weui.io/#form_switch) [代码](https://github.com/Tencent/weui/blob/master/src/example/form/form_switch.html)
- form 原生选择框
[预览](https://weui.io/#form_select) [代码](https://github.com/Tencent/weui/blob/master/src/example/form/form_select.html)
- form 模拟选择框
[预览](https://weui.io/#form_select_primary) [代码](https://github.com/Tencent/weui/blob/master/src/example/form/form_select_primary.html)
- form 文本域
[预览](https://weui.io/#form_textarea) [代码](https://github.com/Tencent/weui/blob/master/src/example/form/form_textarea.html)
- gallery
[预览](https://weui.io/#gallery) [代码](https://github.com/Tencent/weui/blob/master/src/example/gallery/gallery.html)
- grid
[预览](https://weui.io/#grid) [代码](https://github.com/Tencent/weui/blob/master/src/example/grid/grid.html)
- half-screen-dialog
[预览](https://weui.io/#half-screen-dialog) [代码](https://github.com/Tencent/weui/blob/master/src/example/half-screen-dialog/half-screen-dialog.html)
- icons
[预览](https://weui.io/#icons) [代码](https://github.com/Tencent/weui/blob/master/src/example/icons/icons.html)
- list
[预览](https://weui.io/#list) [代码](https://github.com/Tencent/weui/blob/master/src/example/list/list.html)
- loadmore
[预览](https://weui.io/#loadmore) [代码](https://github.com/Tencent/weui/blob/master/src/example/loadmore/loadmore.html)
- msg 成功页
[预览](https://weui.io/#msg_success) [代码](https://github.com/Tencent/weui/blob/master/src/example/msg/msg_success.html)
- msg 失败页
[预览](https://weui.io/#msg_warn) [代码](https://github.com/Tencent/weui/blob/master/src/example/msg/msg_warn.html)
- navbar
[预览](https://weui.io/#navbar) [代码](https://github.com/Tencent/weui/blob/master/src/example/navbar/navbar.html)
- panel
[预览](https://weui.io/#panel) [代码](https://github.com/Tencent/weui/blob/master/src/example/panel/panel.html)
- picker
[预览](https://weui.io/#picker) [代码](https://github.com/Tencent/weui/blob/master/src/example/picker/picker.html)
- preview
[预览](https://weui.io/#preview) [代码](https://github.com/Tencent/weui/blob/master/src/example/preview/preview.html)
- progress
[预览](https://weui.io/#progress) [代码](https://github.com/Tencent/weui/blob/master/src/example/progress/progress.html)
- searchbar
[预览](https://weui.io/#searchbar) [代码](https://github.com/Tencent/weui/blob/master/src/example/searchbar/searchbar.html)
- slider
[预览](https://weui.io/#slider) [代码](https://github.com/Tencent/weui/blob/master/src/example/slider/slider.html)
- tabbar
[预览](https://weui.io/#tabbar) [代码](https://github.com/Tencent/weui/blob/master/src/example/tabbar/tabbar.html)
- toast
[预览](https://weui.io/#toast) [代码](https://github.com/Tencent/weui/blob/master/src/example/toast/toast.html)
- uploader
[预览](https://weui.io/#uploader) [代码](https://github.com/Tencent/weui/blob/master/src/example/uploader/uploader.html)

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
