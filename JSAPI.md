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

##  WeixinJSBridge所提供的函数
|  函数  | 用途 | 通用形式 |
|  :--  |  :--  |  :--  |
|  invoke  | 调用指定API | WeixinJSBridge.invoke("API名称", {调用参数}, <回调函数>); |
|  on  | 监听事件 | WeixinJSBridge.on("事件名称", <回调函数>); |












