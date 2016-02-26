Card`weui_card`由head（可选）、body、foot（可选）三部分组成，主要承载了图文组合列表`weui_media_appmsg`、文字组合列表`weui_media_text`以及小图文组合列表`weui_media_text`。

body部分根据不同业务可自定义不同的内容。foot部分默认支持“查看更多”的样式，需要在`weui_card`扩展一个`weui_card_access`的类。

图文组合列表项包括封面图、标题与描述，封面图居左，与文字垂直居中对齐；文字列表项包括标题与描述，可附加相关信息，例如来源、日期等。

![Card](https://cloud.githubusercontent.com/assets/4378939/13348818/b0944a9c-dcb0-11e5-9614-ebccaa6f387c.png)


`        <div class="weui_card weui_card_access">`
            `<div class="weui_card_hd">图文组合列表</div>`
            `<div class="weui_card_bd">`
                `<a href="javascript:void(0);" class="weui_media_box weui_media_appmsg">`
                    `<div class="weui_media_hd">`
                        `<img class="weui_media_appmsg_thumb" src="" alt="">`
                    `</div>`
                    `<div class="weui_media_bd">`
                        `<h4 class="weui_media_title">标题一</h4>`
                        `<p class="weui_media_desc">由各种物质组成的巨型球状天体，叫做星球。星球有一定的形状，有自己的运行轨道。</p>`
                    `</div>`
                `</a>`
            `</div>`
            `<a class="weui_card_ft" href="javascript:void(0);">查看更多</a>`
        `</div>`