Panel`weui-panel`由head（可选）、body、foot（可选）三部分组成，主要承载了图文组合列表`weui-media_appmsg`、文字组合列表`weui-media-box_text`以及小图文组合列表`weui-media-box_small-appmsg`。

body部分根据不同业务可自定义不同的内容。foot部分默认支持“查看更多”的样式，需要在`weui-panel`扩展一个`weui-panel_access`的类。

![Panel](https://cloud.githubusercontent.com/assets/4378939/13351269/78a62640-dcc0-11e5-9855-ee000778842c.png)

图文组合列表：包括封面图、标题与描述，封面图居左，与文字垂直居中对齐，示例代码如下：

```html
<div class="weui-panel weui-panel_access">
    <div class="weui-panel__hd">图文组合列表</div>
    <div class="weui-panel__bd">
        <a href="javascript:void(0);" class="weui-media-box weui-media-box_appmsg">
            <div class="weui-media__hd">
                <img class="weui-media__thumb" src="..." alt="">
            </div>
            <div class="weui-media__bd">
                <h4 class="weui-media__title">标题一</h4>
                <p class="weui-media__desc">由各种物质组成的巨型球状天体，叫做星球。星球有一定的形状，有自己的运行轨道。</p>
            </div>
        </a>
        <a href="javascript:void(0);" class="weui-media-box weui-media-box_appmsg">
            <div class="weui-media__hd">
                <img class="weui-media__thumb" src="..." alt="">
            </div>
            <div class="weui-media__bd">
                <h4 class="weui-media__title">标题二</h4>
                <p class="weui-media__desc">由各种物质组成的巨型球状天体，叫做星球。星球有一定的形状，有自己的运行轨道。</p>
            </div>
        </a>
    </div>
    <div class="weui-panel__ft">
        <a href="javascript:void(0);" class="weui-cell weui-cell_access weui-cell_link">
            <div class="weui-cell__bd">查看更多</div>
            <span class="weui-cell__ft"></span>
        </a>    
    </div>
</div>
<div class="weui-panel weui-panel_access">
    <div class="weui-panel__hd">文字组合列表</div>
    <div class="weui-panel__bd">
        <div class="weui-media-box weui-media-box_text">
            <h4 class="weui-media__title">标题一</h4>
            <p class="weui-media__desc">由各种物质组成的巨型球状天体，叫做星球。星球有一定的形状，有自己的运行轨道。</p>
        </div>
        <div class="weui-media-box weui-media-box_text">
            <h4 class="weui-media__title">标题二</h4>
            <p class="weui-media__desc">由各种物质组成的巨型球状天体，叫做星球。星球有一定的形状，有自己的运行轨道。</p>
        </div>
    </div>
    <div class="weui-panel__ft">
        <a href="javascript:void(0);" class="weui-cell weui-cell_access weui-cell_link">
            <div class="weui-cell__bd">查看更多</div>
            <span class="weui-cell__ft"></span>
        </a>    
    </div>
</div>
<div class="weui-panel">
    <div class="weui-panel__hd">小图文组合列表</div>
    <div class="weui-panel__bd">
        <div class="weui-media-box weui-media-box_small-appmsg">
            <div class="weui-cells">
                <a class="weui-cell weui-cell_access" href="javascript:;">
                    <div class="weui-cell__hd"><img src="..."></div>
                    <div class="weui-cell__bd weui-cell_primary">
                        <p>文字标题</p>
                    </div>
                    <span class="weui-cell__ft"></span>
                </a>
                <a class="weui-cell weui-cell_access" href="javascript:;">
                    <div class="weui-cell__hd"><img src="..."></div>
                    <div class="weui-cell__bd weui-cell_primary">
                        <p>文字标题</p>
                    </div>
                    <span class="weui-cell__ft"></span>
                </a>
            </div>
        </div>
    </div>
</div>
<div class="weui-panel">
    <div class="weui-panel__hd">文字列表附来源</div>
    <div class="weui-panel__bd">
        <div class="weui-media-box weui-media-box_text">
            <h4 class="weui-media__title">标题一</h4>
            <p class="weui-media__desc">由各种物质组成的巨型球状天体，叫做星球。星球有一定的形状，有自己的运行轨道。</p>
            <ul class="weui-media__info">
                <li class="weui-media__info__meta">文字来源</li>
                <li class="weui-media__info__meta">时间</li>
                <li class="weui-media__info__meta weui-media__info__meta_extra">其它信息</li>
            </ul>
        </div>
    </div>
</div>
```