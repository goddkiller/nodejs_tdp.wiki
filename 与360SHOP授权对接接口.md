###开通（激活）聚合分析

在360shop后台点击”激活“(或者由360shop自行决定默认逻辑)，360shop将license、email、网店标识、域名、是否付费用户通过api传递给聚合，聚合生成secure key和SiteID返回给360Shop。

例子：

* http://mba.fenxi.com/index.php?r=api/shopex/openup
* post
* 参数email=msny@mediav.com&domain=http://test.tmallshop.cn&system=360shop&pay=0&license=1132733337
* email:用户邮箱
* domain:网店域名
* system:360shop(固定)
* pay:0(固定)
* license:360shop给网店发的license或id

360shop记录下secure key和SiteID，并进行siteID植入，保证页面上JS代码中的siteID被正确替换。

###使用聚合分析

点击ShopEx的查看链接，使用Post（暂定）将SiteID、以及根据license、SiteID、secure key生成的加密串发送给MBA。聚合分析会根据SiteID查询license、SiteID、secure key并生成加密串，与ShopEx传递的加密串对比验证，验证通过后进入报表页面。

###数据接口

暂缺，仍在开发中。