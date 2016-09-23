Navbar，顶部 tab，当需要在页面顶部展示 tab 导航时使用，用法与 Tabbar 类似。

![image](https://cloud.githubusercontent.com/assets/4652816/13284130/41649ffc-db2d-11e5-8872-319be7424b34.png)

`.weui_navbar` 通常作为 `.weui_tab` 子元素、`.weui_tab_bd` 的兄弟元素一起使用。结构为：

```html
<div class="weui-tab">
    <div class="weui-navbar">
        <div class="weui-navbar__item weui-bar__item_on">
            选项一
        </div>
        <div class="weui-navbar__item">
            选项二
        </div>
        <div class="weui-navbar__item">
            选项三
        </div>
    </div>
    <div class="weui-tab__panel">

    </div>
</div>
```

`.weui_tab` 作为外层容器，高度撑满它的父容器的高度，`.weui_tab_bd` 作为 tab 的主体内容，占据除了 `.weui_navbar` 以外的全部父容器的高度，`.weui_navbar` 则为底部的导航栏。而 `.weui_navbar_item` 为 `.weui_navbar` 的子元素，表示一个导航区，建议不超过 5 个。

另外，需要给当前激活的 `.weui_navbar_item` 元素添加 `.weui_bar_item_on` 类，来标示当前高亮的条目。

完整的组件代码如下：

```html
<div class="weui-tab">
    <div class="weui-tab__panel">

    </div>
    <div class="weui-tabbar">
        <a href="javascript:;" class="weui-tabbar__item weui-bar__item_on">
            <img src="./images/icon_tabbar.png" alt="" class="weui-tabbar__icon">
            <p class="weui-tabbar__label">微信</p>
        </a>
        <a href="javascript:;" class="weui-tabbar__item">
            <img src="./images/icon_tabbar.png" alt="" class="weui-tabbar__icon">
            <p class="weui-tabbar__label">通讯录</p>
        </a>
        <a href="javascript:;" class="weui-tabbar__item">
            <img src="./images/icon_tabbar.png" alt="" class="weui-tabbar__icon">
            <p class="weui-tabbar__label">发现</p>
        </a>
        <a href="javascript:;" class="weui-tabbar__item">
            <img src="./images/icon_tabbar.png" alt="" class="weui-tabbar__icon">
            <p class="weui-tabbar__label">我</p>
        </a>
    </div>
</div>
```