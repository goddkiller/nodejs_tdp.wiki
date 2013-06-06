###开通（激活）聚合分析

在360shop后台点击”激活“(或者由360shop自行决定默认逻辑)，360shop将license、email、网店标识、域名、是否付费用户通过api传递给聚合，聚合生成SiteID返回给360Shop。

例子：

* URL地址：http://mba.fenxi.com/index.php?r=api/shopex/openup
* HTTP方式：POST
* 参数email=msny@mediav.com&domain=http://test.tmallshop.cn&system=360shop&pay=0&license=1132733337
* email:用户邮箱
* domain:网店域名
* system:360shop(固定)
* pay:0(固定)
* license:360shop给网店发的license或id

返回：

{"status":1,"siteid":"m-23035-0"}

* status:1表示成功，0表示失败
* siteid:生成的此网店在聚合分析内部的唯一标示，需要替换到网店的页面代码中去

360shop记录下SiteID，并进行siteID植入，保证页面上JS代码中的siteID被正确替换。

###使用聚合分析

跳转至聚合分析报表

* url地址：http://mba.fenxi.com/index.php?r=user/login/ticket
* 参数ticket=123123&siteid=m-23035-0
* ticket是360shop提供的一个标示（与360shop账户登录的有效期相同）。
* siteid是之前激活时由360shop保存的。

这个url聚合会再次redirect到360shop：http://xxxx.xxx.cn?ticket=123123&ctl=service&act=check_ticket
由360验证ticket是否正确；360shop验证无误后redirect到：

* url地址：http://mba.fenxi.com/index.php?r=user/login/360shop
* 参数ticket，同前
* siteid同前

然后聚合这边会完成正常的登录；http://xxxx.xxx.cn需要由360shop提供。
为了安全，聚合这几个接口用的都是ip白名单，360shop还需要提供服务器的ip给我们

###数据接口

暂缺，仍在开发中。