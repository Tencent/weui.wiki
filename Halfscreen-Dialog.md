#### Halfscreen Dialog，半屏页面

- 辅助完成当前页面任务时；
- 提醒用户并引导用户的下一步操作时；
- 用户主动发起的任务时。


示例代码如下：

```html
<div style="display: none;">
  <div class="weui-mask"></div>
  <div class="weui-half-screen-dialog">
    <div class="weui-half-screen-dialog__hd">
      <div class="weui-half-screen-dialog__hd__side">
        <button style="display:none;" class="weui-icon-btn weui-icon-btn_goback">返回</button>
        <button class="weui-icon-btn weui-icon-btn_close">关闭</button></div>
      <div class="weui-half-screen-dialog__hd__main">
        <strong class="weui-half-screen-dialog__title">标题</strong>
        <span class="weui-half-screen-dialog__subtitle">标题</span></div>
      <div class="weui-half-screen-dialog__hd__side">
        <button class="weui-icon-btn weui-icon-btn_more">更多</button></div>
    </div>
    <div class="weui-half-screen-dialog__bd">
      <p class="weui-half-screen-dialog__desc">辅助描述内容，可根据实际需要安排</p>
      <p class="weui-half-screen-dialog__tips">辅助提示内容，可根据实际需要安排</p></div>
    <div class="weui-half-screen-dialog__ft">
      <a href="javascript:;" class="weui-btn weui-btn_default">辅助操作</a>
      <a href="javascript:;" class="weui-btn weui-btn_primary">主操作</a></div>
  </div>
</div>
```

预览效果如下：

![image](https://user-images.githubusercontent.com/4378939/61209312-f6f20800-a72b-11e9-93ef-b86940501ce3.png)