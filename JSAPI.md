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
|  ***:confirm  |  用户确定  |
|  ***:cancel  |  用户取消  |
|  ***:ok  |  成功  |
|  ***:fail  |  失败  |
|  system:access_denied <br> access_control:not_allow  |  没有权限（你不在白名单内或在黑名单内）  |
|  system:function_not_exist  |  当前版本不支持或方法不存在  |

### 关于API的权限问题：

并不是所有的JS API都是开放的，大部分API还是需要通过申请权限后才能使用。权限申请请参考公众平台的wiki。


## WeixinJSBridge API

### imagePreview 图片预览接口
条件：Ver4.2+ 

```javascript
WeixinJSBridge.invoke('imagePreview', {
    current: 'http://img1.gtimg.com/10/1048/104857/10485726_980x1200_0.jpg', // 要预览urls中第几张图片的url
    urls: [ // 所有图片的url列表，数组格式
      'http://img1.gtimg.com/10/1048/104857/10485731_980x1200_0.jpg',
      'http://img1.gtimg.com/10/1048/104857/10485726_980x1200_0.jpg',
      'http://img1.gtimg.com/10/1048/104857/10485729_980x1200_0.jpg'
    ]     
  }, function(res){
    //alert(res.err_msg);
});
```

### shareTimeline 分享到朋友圈
条件：Ver4.2+，白名单，**需要在监听'menuitem:share:timeline'的事件里的回调方法中调用**

```javascript
WeixinJSBridge.invoke('shareTimeline',{
    'title':'title', // 分享标题
    'desc':'desc', // 描述
    'link':'http://www.qq.com', // 点击后连接地址
    'img_width':550, // 图片宽度
    'img_height':370, // 图片高度
    'img_url': 'http://img1.gtimg.com/10/1048/104857/10485731_980x1200_0.jpg' // 分享到朋友圈的缩略图url
},function(res){
    //alert(res.err_msg);
});
```

### addContact 添加好友
条件：Ver4.2+，白名单

```javascript
WeixinJSBridge.invoke('addContact',{
    'webtype': 1, // 添加联系人的场景,1表示企业联系人,现在只有1
    'username': 'username' // 添加联系人的微信号
},function(res){
    //alert(res.err_msg);
});
```
返回值：

|  err_msg  | 说明 |
|  :--  |  :--  |
|  add_contact:added  |  已经是好友  |


### sendAppMessage 发送给朋友
条件：Ver4.2+，白名单，**需要在监听'menuitem:share:appmessage'的事件里的回调方法中调用**

```javascript
WeixinJSBridge.invoke('sendAppMessage',{
    'type': 'link', // 非必填，music,vido或link,默认为link。
    'data_url': '', // 非必填，连接地址,如音乐的mp3数据地址,供内置播放器使用
    'appid': 'wx1234567890', // 公众号appID
    'img_url': 'http://pnewsapp.tc.qq.com/newsapp_bt/0/9963967/640', // 缩略图地址
    'img_height':370, // 缩略图高度
    'img_width':550, // 缩略图宽度
    'link':'http://view.inews.qq.com/a/WXN2013101101385701', // 链接地址
    'desc':'desc', // 描述
    'title':'title' // 标题
},function(res){
    //alert(res.err_msg);
});
```
返回值：

|  err_msg  | 说明 |
|  :--  |  :--  |
|  send_app_msg:title_desc_link_empty  |  标题描述链接其中一个为空  |
|  send_app_msg:title_too_long  |  标题过长  |
|  send_app_msg:desc_too_long  |  描述过长返回  |
|  send_app_msg:thumb_too_large  |  缩略图过大  |

### scanQRCode 扫描二维码
条件：Ver4.2+，白名单

```javascript
WeixinJSBridge.invoke('scanQRCode',{
    'desc' : 'desc', // 描述
    'needResult' : 1, // 非必填，扫码处理方式。1：直接返回扫描结果，0：扫码结果由微信处理。默认为0
    'scanType':['qrCode','barCode'] // 非必填，扫码类型，参数类型是数组，二维码是'qrCode'，一维码是'barCode'，默认全选
},function(res){
    alert(res.resultStr);
});
```
返回值：

|  返回值  | 说明 |
|  :--  |  :--  |
|  resultStr  |  用户扫码成功后此结果返回，示例：{"scan_code":{"scan_type":"qrcode","scan_result":"http://qq.com"}}  |

### addEmoticon 添加收藏表情
条件：Ver4.3+，白名单

```javascript
WeixinJSBridge.invoke('addEmoticon',{
    'url': 'http://xxx.png', // 表情图url。需为png，且大小在32k以下
    'thumb_url': 'http://xxx.png', // 缩略图url。需为png，且大小在32k以下。url与thumb_url不能相同
    'appid': 'wx1234567890' // 公众号的appid
},function(res){
    //alert(res.err_msg);
});
```
返回值：

|  err_msg  | 说明 |
|  :--  |  :--  |
|  send_app_msg:title_desc_link_empty  |  标题描述链接其中一个为空  |
|  send_app_msg:title_too_long  |  标题过长  |
|  send_app_msg:desc_too_long  |  描述过长返回  |
|  send_app_msg:thumb_too_large  |  缩略图过大  |

