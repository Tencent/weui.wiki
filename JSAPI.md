# 微信JSAPI

## 使用前注意事项：
JS API建立在客户端浏览器内置JS对象WeixinJSBridge上。然而WeixinJSBridge并不是WebView一打开就有了，客户端需要初始化这个对象，当这个对象准备好的时候，客户端会抛出事件"WeixinJSBridgeReady"。因此，在调用WeixinJSBridge相关api时，需要做好WeixinJSBridge存在与否的判断：

```javascript
if (typeof WeixinJSBridge == "object" && typeof WeixinJSBridge.invoke == "function") {
    callback();
} else {
    if (document.addEventListener) {
        document.addEventListener("WeixinJSBridgeReady", callback, false);
    } else if (document.attachEvent) {
        document.attachEvent("WeixinJSBridgeReady", callback);
        document.attachEvent("onWeixinJSBridgeReady", callback);
    }
}
//callback即为调用WeixinJSBridge的相关接口的函数
```

##  WeixinJSBridge提供的方法

|  方法名  | 用途 | 通用形式 |
|  :--  |  :--  |  :--  |
|  invoke  | 调用指定API | WeixinJSBridge.invoke("API名称", {调用参数}, <回调函数>); |
|  on  | 监听事件 | WeixinJSBridge.on("事件名称", <回调函数>); |

invoke的回调函数中参数err_msg的一般返回值：

|  err_msg  | 说明 |
|  :--  |  :--  |
|  ***:cancel  |  用户取消  |
|  ***:ok  |  成功  |
|  ***:fail  |  失败  |
|  system:access_denied <br> access_control:not_allow  |  没有权限  |
|  system:function_not_exist  |  当前版本不支持或方法不存在  |

### 关于API的权限问题：

并不是所有的JS API都是开放的，大部分API还是需要通过申请权限后才能使用。权限申请请参考公众平台的wiki。


## WeixinJSBridge API

### imagePreview 图片预览接口
Ver: V4.2+
```javascript
WeixinJSBridge.invoke('imagePreview', {
    current: 'http://img1.gtimg.com/10/1048/104857/10485726_980x1200_0.jpg', // 必填，要预览urls中第几张图片的url
    urls: [ // 必填，所有图片的url列表，数组格式
      'http://img1.gtimg.com/10/1048/104857/10485731_980x1200_0.jpg',
      'http://img1.gtimg.com/10/1048/104857/10485726_980x1200_0.jpg',
      'http://img1.gtimg.com/10/1048/104857/10485729_980x1200_0.jpg'
    ]     
  }, function(res){
    //alert(res.err_msg);
});
```

### shareTimeline 分享到朋友圈

```javascript
WeixinJSBridge.invoke('shareTimeline',{
    'title':'title~~~', // 分享标题
    'desc':'desc', // 描述
    'link':'http://www.qq.com', // 点击后连接地址
    'img_width':550, // 图片宽度
    'img_height':370, // 图片高度
    'img_url': 'http://img1.gtimg.com/10/1048/104857/10485731_980x1200_0.jpg' // 分享到朋友圈的缩略图url
},function(res){
    //alert(res.err_msg);
});
```





