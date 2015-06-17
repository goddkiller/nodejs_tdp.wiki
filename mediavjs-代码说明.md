##Track JS 目录结构
- ambition: 各种广告投放js
    - mvf_dsp.js，dsp of=2时内部所引用的js。只有简单的logo、渲染image\flash创意的功能
    - mvf_g2.js，of=1时投放广告代码（非常重要）
    - mvf_g.js，ambiton of=2时所使用的js，功能与mvf_dsp.js一样。(具体使用场景咨询投放机同学)
    - mvf_mobile_min.js，移动wap所使用的投放js。
    - mvf_g2d.js，mvf_g2.js + 对联。对联广告位使用
    - mvf_g2f.js，mvf_g2.js + 浮动。浮动广告位使用
    - mvf_g2p.js，mvf_g2.js + 弹窗。弹窗广告位使用
    - 其他，均是mvf_g2的历史版本和定制版本和测试用版本，均可以不关心不维护。
    - release, 压缩后代码存放目录
    - build：线上地址在we22sh 的 /data/static/js下
        - build_2.bat，对应于mvf_g2.js压缩。生成mvf_g2.js压缩版本，生成文件位于release目录下
        - build_dsp.bat, 对应于mvf_dsp.js
        - build_g.bat, 对应于mvf_g.js
        - build_mobile.min.bat,对应于mvf_mobile_min.js
        - build_other.bat，对应于mvf_g2d,mvf_g2f,mvf_g2p
        - 其他，均是历史版本的压缩，可以不关心不维护
        
- js_loader: mba.js和mv.js的加载代码。
    - mvs_src.js， mba.js和mv.js的加载代码。
    - build:
        - build.bat 压缩后文件名为mvl.js
    - 其他的是测试和定制，可以不关心不维护
- mba： mba.js和定制版本存放
    - mba_lite.js（非常重要），mba.js，广告主页面发送请求和收集订单
    - mba_ka.js（非常重要），mba.js的大客户定制版本，减少cookie种植量。
    - m.js，布码简化版
    - mba_ctrp.js 携程定制版
    - mba_shangpin.js 上品定制版
    - mba_mobile.js 移动站定制版
    - mba_vip.js 唯品会定制版
    - yougou_ka.js 优购定制版
    - 其他：历史版本和定制版本和测试用版本，均可以不关心不维护。
    - build:对应js的压缩文件，线上地址在we22sh 的 /data/material/bjjs/下
- other_tracker: IHG定制的订单回传，是用js专门去页面的上的内容来回传
    - ihg_tracker.js  线上地址we22dg的 /data/material/bjjs/js下
- trunk 老.t的mv.js
    -  mvsrc.js, mv.js源码
    -  build 线上地址，we22dg的/data/static下
        - build.cmd 压缩程序
    - docs mv.js的cookie字段说明和流程图

- codes：无用已删除
- fpass：历史上fpass的代码，已无用

##mvf_g2.js
- 上线：
    - 修改---
    - 测试：同目录下的test.html打开，用fiddler把mvf_g2.js redirect到本地的源文件，刷ie、chrome。
    - 提交git。把git的master的 /ambition/release/mvf_g2.js覆盖we22sh的/data/static/js下同名（/home/caotl/deploy_mvf_g2.sh是个简陋的覆盖脚本，可以参考）
    - 清cdn cache。
- 广告位布码的参数举例说明
    - mediav_ad_pub = 'YZfAvB_1035099';//showid _ 广告位id
    - mediav_ad_ref //对应于ref参数
    - mediav_ad_logo // 是否展示小Vlogo
    - mediav_ad_host //设置投放机host，默认 show.g.mediav.com
    - mediav_addition =“a=1&b=1” //在show.g.media.com/s?xxxxx....xxx&a=1&b=2
    - mediav_ad_listenurl //在点击广告时，发向这个地址发请求
    - mediav_default_material //放天窗的素材地址
    - mediav_default_turl //防天窗的监测地址
    - mediav_default_overtime //检查防天窗的时间，默认3s
    - mediav_default_overtime //防天窗的点击地址
- 程序执行简单流程：
    - 入口方法：mediav.ad.init line 823
        1. 读取全局变量mediav_ad_pub;mediav_ad_width这些，生成mediav.configs对象，同时把这些全局变量设置为null，以防止对后面广告位影响。
        2. 生成容器html，并写入页面中
        3. 拼创意曝光url，通过document.write script标签方式嵌入页面。
        4. 如果是普通创意，show.g.mediav.com的返回js会调用mediav.makeImage或者mediav.makeFlash
        5. 如果是外部dsp创意，show.g.mediav.com的返回js会调用mediav.write和mediav.track
        6. 如果动态模板的创意，mvf_g2.js不做任何事情。
        - 完
    - 更多细节看程序和注释。


##mba.js\mvl.js
- 上线
    - 测试：用已有的广告主站点(或者www.fenxi.com)，用fiddler把mvl.js或mba.js redirect到本地
    - 覆盖we22sh上的文件
    - 清cdn
- mba.js的字段：http://wiki.corp.mediav.com/index.php/Mba%E6%97%A5%E5%BF%97%E6%A0%BC%E5%BC%8F
    - 如果需要理清mba的日志逻辑，需要明白这块。(聚合的优先级降低，这块逻辑可能不需要梳理了，这块可以问北京聚合的同学)
- mba.js 简单流程：mba.js的本质就是发出一个http请求，请求参数中带上所需要收集的参数。
    0. 第一步，初始化，从line 1052 updateSession().
    1. mediav.runCmd.push, 此函数是一个执行器.页面上的布码的_mvq.push函数就是执行的这个函数
    2. _mvq.push(["$xxx",xxxx])都会去调用command.xxx函数。其中最主要的函数就是command.$logConversion
    3. _mvq.push(["$addGoods",xxx])回传单品，可以看command.$addGoods函数
    4. 同理，订单回传的关键函数 _mvq.push(["$logOrder"], xxxx)，看command.$logOrder函数
- 广告跟踪osr的逻辑
    0. 用户点击广告，show.g.mediav.com/c?xxxxx, http的response里会有set-cookie: _mvcdn22930:mvsrc=xxx&mvcam=xxx&osr=xxx. 22930是广告主id
    1. 用户游览广告主网站，mba.js会通过刚创建script标签方式发请求到torpedo投放机($logConversion函数)。torpedo会反回_mvcdn22930的内容
    2. mba.js解析返回的_mvcdn22930内容中的osr，并种到广告主的域下的cookie中(sendRequestByJsonp函数的callback)
    3. 用户再次游览广告主网站或下单时，mba.js会读取广告主域下的osr参数，并放在单回传请求里

    
