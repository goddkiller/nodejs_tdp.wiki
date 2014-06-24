p=. *Hive报表设计*


|版本|时间|作者|
|0.5|2014-01-10|姚轶珺、刘波|



{{>toc}}


h1. 项目目标

在hive上建立最细粒度的点击，曝光，营销点，订单等的计数统计信息。数据来源为session log和dsp log。

h1. 报表维度和指标

h2. 维度

# date
#* 日期
#* type: STRING
#* source: sessionlog
#* 计算周期: daily
# hour
#* 小时
#* type: INT
#* value: 0-23 
# struct geo_info
## country
##* location表中国家对应的ID
##* type: INT
##* source: sessionlog和dsp日志
##* 获取方式: sessionlog的CookieEvent.geoInfo.country；dsp日志的request.params#'ip'，在ip表中所属ip段的country_id字段
## province
##* location表中省对应的ID
##* type: INT
##* source: sessionlog和dsp日志
##* 获取方式: sessionlog的CookieEvent.geoInfo.province；dsp日志的request.params#'ip'，在ip表中所属ip段的province_id字段
## city
##* location表中市对应的ID
##* type: INT
##* source: sessionlog和dsp日志
##* 获取方式: sessionlog的CookieEvent.geoInfo.city；dsp日志的request.params#'ip'，在ip表中所属ip段的city_id字段
## county
##* location表中县对应的ID
##* type: INT
##* source: sessionlog和dsp日志
##* 获取方式: sessionlog的CookieEvent.geoInfo.county；dsp日志的request.params#'ip'，在ip表中所属ip段的county_id字段
# publisher_id
#* 媒体在publisher表中对应的id
#* type: INT
#* source: sessionlog
#* 获取方式: sessionlog的CookieEvent.publisherId；dsp该字段为0
# channel_id
#* 频道在channel表中对应的id
#* type: INT
#* source: sessionlog
#* 获取方式: sessionlog的CookieEvent.channelId；dsp该字段为0
# adspace_id
#* 广告位在adspace表中对应的id
#* type: INT
#* source: sessionlog
#* 获取方式: sessionlog的CookieEvent.adspaceId；dsp该字段为0
# advertiser_id
#* 广告主在advertiser表中对应的id
#* type: INT
#* source: sessionlog和dsp日志
#* 获取方式: sessionlog的CookieEvent.advertiserId；dsplog该字段为response.candidates[].advertiserId
# campaign_id
#* 活动在campaign表中对应的id
#* type: INT
#* source: sessionlog和dsp日志
#* 获取方式: sessionlog的CookieEvent.campaignId；dsplog该字段为response.candidates[].campaignId
# solution_id
#* 投放在solution表中对应的id
#* type: INT
#* source: sessionlog和dsp日志
#* 获取方式: sessionlog的CookieEvent.solutionId；dsplog该字段为response.candidates[].solutionId
# banner_id
#* 创意在banner表中对应的id
#* type: INT
#* source: sessionlog和dsp日志
#* 获取方式: sessionlog的CookieEvent.bannerId；dsplog该字段为response.candidates[].creativeId
# click_id
#* 点击在banner_click表中对应的id
#* type: BIGINT
#* source: sessionlog
#* 获取方式: sessionlog的CookieEvent.clickId；dsplog该字段为0
# entity
#* 广告位所属实体
#* type: STRING
#* value: galileo/adviva/pubviva/"0"
#* source: sessionlog
#* 获取方式：sessionlog的CookieEvent.entityType（实际是按照adspace, channel, publisher的优先顺序，确定entity所取值）；dsp该字段为"0"
# solution_entity
#* 投放所属实体
#* type: STRING
#* value: galileo/adviva/pubviva/"0"
#* source: sessionlog
#* 获取方式：sessionlog的CookieEvent.solutionType（实际是按照solution, campaign, advertiser的优先顺序，确定solution_entity所取值）；dsp该字段为"galileo"
# struct device_info
## os
##* 操作系统
##* type: STRING
##* source: sessionlog和dsp日志
##* 获取方式: sessionlog的CookieEvent.os；dsp日志的request.params#'agent'字段解析出os信息。
## browser
##* 浏览器
##* type: STRING
##* source: sessionlog和dsp日志
##* 获取方式: CookieEvent.browser；dsp日志的request.params#'agent'字段解析出browser信息
## mobile
##* 是否移动设备
##* type: BOOLEAN
##* source: sessionlog和dsp日志
##* 获取方式: CookieDailyLog.mobileDevice；dsp日志的request.params#'agent'字段解析出是否移动设备信息。
# struct domain_info
## name
##* 域名
##* type: STRING
##* value: 对于dsp日志，该维度值为对应的二级域名；对于其他日志，该值为NULL。
##* source: dsp原始日志和sessionlog
##* 获取方式: 域名字段是dsp日志特有的维度。由于dsp日志没有媒体的维度信息，所以我们将日志中url的domain取出作为媒体的维度。我们使用com.mediav.dsp.log.pig.GetDomain(url)来取得这个值。对于dsp原始日志，url为response.publisherUrl。对于sessionlog，url为CookieEvent.dspLogInfo.response.publisherUrl。
## hash
##* 域名hash
##* type: STRING
##* value: 对于dsp日志，对domain做murmur hash获取；对于其他日志，该值为NULL。
##* source: domain
##* 获取方式: 当得到了domain后，通过com.mediav.common.pig.CalcMurmurHash(domain)获取改值。本字段和domain将组合成struct domain_info。
# struct adspace_info
## adspace_width
##* 广告位宽度
##* type: INT
##* source: sessionlog和dsp日志
##* 获取方式: sessionlog的CookieEvent.adspaceWidth；dsp日志的response.candidates[].width
## adspace_height
##* 广告位高度
##* type: INT
##* source: sessionlog和dsp日志
##* 获取方式: sessionlog的CookieEvent.adspaceHeight；dsp日志的response.candidates[].height
## adspace_position
##* 广告位位置，广告位在页面的第几屏
##* type: STRING
#* source: sessionlog和dsp日志
#* 获取方式: sessionlog的CookieEvent.adspacePosition；dsp日志的response.candidates[].adspacePosition。
# bidmode
#* 结算方式
#* type: STRING
#* value: CPM, CPC,不存在为NULL
#* source: sessionlog和dsp日志
#* 获取方式: sessionlog的CookieEvent.bidMode；dsp日志的response.candidates[].bidMode
# exchanger
#* exchanger id
#* type: STRING
#* value: 非dsp日志该值为-1
#* source: dsp日志，sessionlog
#* 获取方式: dsp日志为request.requester；sessionlog为CookieEvent.dspLogInfo.request.requester(CookieEvent.exchangerId可能不存在)
# front_labels
#* 创意被选出的前端标签
#* type: ARRAY<INT>
#* value: 不存在为null
#* source: sessionlog
#* 获取方式：CookieEvent.frontLabels
# dimension_ids
#* 定向方式ids
#* type: ARRAY<INT>
#* value: 不存在为null
#* source: sessionlog
#* 获取方式：frontLabels中每个INT取前八位，并去重
# app_info
## app_name
##* app在日志中的id
##* type: STRING
##* value: 如果不是移动app的日志，则为null
##* source: dsp原始日志request和sessionlog的s,c,t日志
##* 获取方式: request中的mobileData.appName,sessionlog中的cookieEvent.mobileData.appName
## app_name_hash
##* app的id加上exchange之后的hash值
##* type: STRING
##* value: 如果不是移动app的日志，则为null
##* source: dsp原始日志request和sessionlog的s,c,t日志
##* 获取方式: mobileData.appName+exchange做murmurhash，无符号右移16位得到
# device_type
#* 流量类型
#* type: STRING
#* source: dsp原始日志中的request和sessionlog中的s,c,t日志
#* 获取方式: dsp原始日志request不存在mobileData,则为PC流量,否则为MOBILE流量. sessionlog中cookieEvent不存在mobileData,则为PC流量,否则为MOBILE流量.
# ad_container
#* 流量类型
#* type: STRING
#* source: dsp原始日志中的request和sessionlog中的s,c,t日志
#* 获取方式: dsp原始日志request中存在mobileData的情况下,如果appFlag为true,则为APP,为false的话,则为WEB,不存在mobileData的话也为WEB. sesssionlog中cookieEvent存在mobileData的情况下,如果appFlag为true,则为APP,为false的话,则为WEB,不存在mobileData的话也为WEB.
# cookie
#* type: STRING
#* source: dsp日志，sessionlog
#* 获取方式: dsp日志优先取ResponseInfo.showMvid，没有值的话取ResponseInfo.mvid；sessionlog取CookieEvent.cookie
# ip
#* type: INT
#* source: dsp日志，sessionlog
#* 获取方式: dsp日志为RequestInfo.params#ip；sessionlog为CookieEvent.ip(默认值为0)
# dmp_labels
#* type: INT
#* source: dsp日志，sessionlog
#* 获取方式: dsp日志为ResponseInfo.candidates[].dmpLabelPrices.LabelPrice.labelId以逗号为分隔符组合为string，且如果dmpLogicType为OR，该string开头加上“*”；sessionlog为CookieEvent.dmpLogicType和dmpLabelPrices两个字段，规则相同

h2. 指标

# click_count
#* 点击数
#* type: BIGINT
#* source: sessionlog
#* 获取方式: 该维度组合下CookieEvent.eventType=99(.c)的CookieEvent的累加计数
# valid_click_count
#* 有效点击数
#* type: BIGINT
#* source: sessionlog
#* 获取方式: 该维度组合下valid=1，CookieEvent.eventType=99(.c)的CookieEvent的累加计数
# show_count
#* 曝光数
#* type: BIGINT
#* source: sessionlog
#* 获取方式: 该维度组合下CookieEvent.eventType=115(.s)的CookieEvent的累加计数
# valid_show_count
#* 有效点击数
#* type: BIGINT
#* source: sessionlog
#* 获取方式: 该维度组合下valid=1，CookieEvent.eventType=115(.s)的CookieEvent的累加计数
# view_count
#* view计数
#* type: BIGINT
#* source: sessionlog
#* 获取方式: 该维度组合下CookieEvent.eventType=118(.v)的CookieEvent的累加计数
# gross_order_count
#* 广告主毛订单计数
#* type: INT
#* source: sessionlog
#* 获取方式: 从mediav_base.data_middle_order中获取当天的毛订单数
# realtime_gross_order_count
#* 广告主实时毛订单计数
#* type: INT
#* source: sessionlog
#* 获取方式: 从mediav_base.data_middle_order中获取,点击时间也在当天的毛订单数
# gross_order_price_sum
#* 广告主毛订单总金额
#* type: FLOAT
#* source: sessionlog
#* 获取方式: 从mediav_base.data_middle_order中获取，当天毛订单总金额
# realtime_gross_order_price_sum
#* 广告主实时毛订单总金额
#* type: FLOAT
#* source: sessionlog
#* 获取方式: 从mediav_base.data_middle_order中获取，实时订单总金额
# page_view_count
#* 广告主网站pv数
#* type: BIGINT
#* source:sessionlog
#* 获取方式：该维度组合下CookieEvent.trackInfo.transactionType="GOAL"的CookieEvent的累加计数，不考虑是否有效
# landing_page_count
#* 到达数量
#* type: INT
#* source:sessionlog
#* 获取方式：该维度组合下CookieEvent.trackInfo.landingPage==1的CookieEvent.eventType=116(.t)的CookieEvent的累加计数
# bounce_count
#* 站内跳转数量
#* type: INT
#* source:sessionlog
#* 获取方式：该维度组合下CookieEvent.trackInfo.bouncePage==1的CookieEvent.eventType=116(.t)的CookieEvent的累加计数
# second_landing_page_count
#* 二跳数量
#* type: INT
#* source:sessionlog
#* 获取方式：该维度组合下CookieEvent.trackInfo.new2ndLandingPage==1的CookieEvent.eventType=116(.t)的CookieEvent的累加计数
# fee_show_count
#* 所有可以计费之曝光数（不考虑是否有效）
#* type：BIGINT
#* source：sessionlog
#* 获取方式：该维度组合下CookieEvent.bidMode=='CPM'，CookieEvent.fee >= 0, 且CookieEvent.eventType=115(.s)的CookieEvent的累加计数
# fee_click_count
#* 所有可以计费之点击数（不考虑是否有效）
#* type：BIGINT
#* source：sessionlog
#* 获取方式：该维度组合下CookieEvent.bidMode=='CPC'，CookieEvent.fee >= 0, 且CookieEvent.eventType=99(.c)的CookieEvent的累加计数
# inner_bid_success_count
#* 内部竞价胜出计数
#* type: INT
#* source: dsp日志
#* 获取方式: 根据dsp request日志的response.candidates[].bidPrice的个数来计数
# inner_bid_success_total
#* 内部竞价胜出价格累计，unit：10 ^-5^ 元
#* type: BIGINT
#* source: dsp日志
#* 获取方式: 根据dsp request日志的response.candidates[].bidPrice来累加
# auction_price_total
#* 外部竞价价格累计
#* type: BIGINT，unit: 10 ^-6^ 元
#* source: dsp日志
#* 获取方式: 根据dsp request日志的response.candidates[].auctionPrice来累加
# auction_success_total
#* 外部竞价成功价格累计
#* type: BIGINT，unit: 10 ^-6^ 元
#* source: sessionlog
#* 获取方式: show日志的DspLogInfo.showInfo.auctionPrice累加
# winprice_total
#* 外部竞价结算价格累计
#* type: BIGINT, unit: 10 ^-6^ 元
#* source: session log
#* 获取方式： sessionlog的show日志，CookieEvent.dspLogInfo.showInfo.winprice的累加
# revenue
#* 投放收入
#* type: BIGINT, unit: 10 ^-5^ 元
#* source: sessionlog(有效的c或s日志)
#* 获取方式: CookieEvent.fee，需考虑bidmode相关性
# max_revenue
#* 投放收入最大值
#* type: BIGINT, unit: 10 ^-5^ 元
#* source: sessionlog
#* 获取方式: CookieEvent.fee，同一个维度组合下，revenue最大值
# min_revenue
#* 投放收入最小值
#* type: BIGINT, unit: 10 ^-5^ 元
#* source: sessionlog
#* 获取方式: CookieEvent.fee，同一个维度组合下，revenue最小值
# request_count
#* dsp请求计数
#* type: INT
#* source: dsp log
#* 获取方式: dsp request的计数
# request_bid_participated_count
#* dsp请求中参与竞价的计数
#* type: INT
#* source: dsp log 
#* 获取方式: dsplog中response.candidates[].length() != 0,则是一条参与竞价的记录，累加该记录数
# request_bid_success_count
#* dsp请求竞价成功计数
#* type: INT
#* source: dsp log（.u部分）
#* 获取方式: dsp request（.u）的计数
# register_count
#* 注册数
#* type: INT
#* source: session log
#* 获取方式: CookieEvent中eventType==116 AND (trackInfo.transactionType=='TRAN' OR trackInfo.transactionType=='TRAN2') AND trackInfo.orderType==1
# new_visiter_count
#* 新访客数
#* type: INT
#* source: sessionlog
#* 获取方式: CookieEvent中eventType==116 AND trackInfo.transactionType=='GOAL' AND CookieEvent.extfield#'qzja'.split(".")[10]为0或者1，认为是一个新访客，累加新访客的个数
# valid_request_listen
#* 有效监听数
#* type: INT
#* source: dsp log
#* 获取方式: 先按response.candidates[]个数累加，如果response中存在bidStatus，并且bidStatus∈[0,100)，而且bidRequestInfo. adspaceInfo[]个数大于response.candidates[]个数，再按bidRequestInfo. adspaceInfo[]个数-response.candidates[]个数累加
# request_listen
#* 有效监听数
#* type: INT
#* source: dsp log
#* 获取方式: 先按response.candidates[]个数累加，如果bidRequestInfo. adspaceInfo[]个数大于response.candidates[]个数，再按bidRequestInfo. adspaceInfo[]个数-response.candidates[]个数累加
# valid_fee_show_count
#* 实际计费的有效展示
#* type：BIGINT
#* source：sessionlog
#* 获取方式：该维度组合下CookieEvent.bidMode=='CPM'，CookieEvent.fee >= 0, 且CookieEvent.eventType=115(.s)的有效CookieEvent的累加计数
# valid_fee_click_count
#*  实际计费的有效点击
#* type：BIGINT
#* source：sessionlog
#* 获取方式：该维度组合下CookieEvent.bidMode=='CPC'，CookieEvent.fee >= 0, 且CookieEvent.eventType=99(.c)的有效CookieEvent的累加计数
# dmp_label_revenue
#* 第三方标签收入(单次收费)
#* type: BIGINT, unit: 10 ^-5^ 元
#* source：sessionlog
#* 获取方式：该维度组合下CookieEvent.bidMode=='CPM'，CookieEvent.fee >= 0, 且CookieEvent.eventType=115(.s)的有效CookieEvent.dmpLabelPrices累加求和

h2. 维度和指标对应关系

打钩表示该指标的该维度会有多个取值，即该指标在该维度下的细分是有意义的

实心黑色原形表示该指标的该维度取值我们计算的时候没法确定
  原因1：如request_count在广告主的五个维度上，cand可能有多个，没法确定维度填哪个
  原因2：如dsp相关的指标在媒体的3个维度上，取值都为0
  原因3：如view_count在exchanger维度上，两者没关系，所以没有值

||1.geo_info|2.publisher_id|3.channel_id|4.adspace_id|5.advertiser_id|6.campaign_id|7.solution_id|8.banner_id|9.click_id|
|1.click_count|√|√|√|√|√|√|√|√|√|
|2.valid_click_count|√|√|√|√|√|√|√|√|√|
|3.show_count|√|√|√|√|√|√|√|√|√|
|4.valid_show_count|√|√|√|√|√|√|√|√|√|
|5.view_count|√|√|√|√|√|√|√|√|√|
|6.gross_order_count|√|√|√|√|√|√|√|√|√|
|7.realtime_gross_order_count|√|√|√|√|√|√|√|√|√|
|8.gross_order_price_sum|√|√|√|√|√|√|√|√|√|
|9.realtime_gross_order_price_sum|√|√|√|√|√|√|√|√|√|
|10.page_view_count|√|√|√|√|√|√|√|√|√|
|11.landing_page_count|√|√|√|√|√|√|√|√|√|
|12.bounce_count|√|√|√|√|√|√|√|√|√|
|13.second_landing_page_count|√|√|√|√|√|√|√|√|√|
|14.fee_show_count|√|√|√|√|√|√|√|√|√|
|15.fee_click_count|√|√|√|√|√|√|√|√|√|
|16.inner_bid_success_count|√|*●*|*●*|*●*|√|√|√|√|*●*|
|17.inner_bid_success_total|√|*●*|*●*|*●*|√|√|√|√|*●*|
|18.auction_price_total|√|*●*|*●*|*●*|√|√|√|√|*●*|
|19.auction_success_total|√|*●*|*●*|*●*|√|√|√|√|*●*|
|20.winprice_total|√|*●*|*●*|*●*|√|√|√|√|*●*|
|21.revenue|√|√|√|√|√|√|√|√|√|
|22.max_revenue|√|√|√|√|√|√|√|√|√|
|23.min_revenue|√|√|√|√|√|√|√|√|√|
|24.request_count|√|*●*|*●*|*●*|*●*|*●*|*●*|*●*|*●*|
|25.request_bid_success_count|√|*●*|*●*|*●*|*●*|*●*|*●*|*●*|*●*|
|26.request_bid_participated_count|√|*●*|*●*|*●*|*●*|*●*|*●*|*●*|*●*|
|27.register_count|√|√|√|√|√|√|√|√|√|
|28.new_visiter_count|√|√|√|√|√|√|√|√|√|
|29.valid_request_listen|√|*●*|*●*|*●*|√|√|√|√|*●*|
|30.request_listen|√|*●*|*●*|*●*|√|√|√|√|*●*|

||10.date|11.hour|12.entity|13.solution_entity|14.device_info|15.domain_info|16.adspace_info|17.bidmode|18.exchanger|19.front_lables|20.dimension_id|21.app_info|22.device_type|23.ad_container|
|1.click_count|√|√|√|√|√|√|√|√|√|√|√|√|√|√|
|2.valid_click_count|√|√|√|√|√|√|√|√|√|√|√|√|√|√|
|3.show_count|√|√|√|√|√|√|√|√|√|√|√|√|√|√|
|4.valid_show_count|√|√|√|√|√|√|√|√|√|√|√|√|√|√|
|5.view_count|√|√|√|√|√|*●*|√|*●*|*●*|*●*|*●*|*●*|*●*|*●*|
|6.gross_order_count|√|√|√|√|√|√|*●*|*●*|√|*●*|*●*|√|√|√|
|7.realtime_gross_order_count|√|√|√|√|√|√|*●*|*●*|√|*●*|*●*|√|√|√|
|8.gross_order_price_sum|√|√|√|√|√|√|*●*|*●*|√|*●*|*●*|√|√|√|
|9.realtime_gross_order_price_sum|√|√|√|√|√|√|*●*|*●*|√|*●*|*●*|√|√|√|
|10.page_view_count|√|√|√|√|√|√|*●*|*●*|√|√|√|√|√|√|
|11.landing_page_count|√|√|√|√|√|√|*●*|*●*|√|√|√|√|√|√|
|12.bounce_count|√|√|√|√|√|√|*●*|*●*|√|√|√|√|√|√|
|13.second_landing_page_count|√|√|√|√|√|√|*●*|*●*|√|√|√|√|√|√|
|14.fee_show_count|√|√|√|√|√|√|√|√|√|√|√|√|√|√|
|15.fee_click_count|√|√|√|√|√|√|√|√|√|√|√|√|√|√|
|16.inner_bid_success_count|√|√|√|√|√|√|√|√|√|√|√|√|√|√|
|17.inner_bid_success_total|√|√|√|√|√|√|√|√|√|√|√|√|√|√|
|18.auction_price_total|√|√|√|√|√|√|√|√|√|√|√|√|√|√|
|19.auction_success_total|√|√|√|√|√|√|√|√|√|√|√|√|√|√|
|20.winprice_total|√|√|√|√|√|√|√|√|√|√|√|√|√|√|
|21.revenue|√|√|√|√|√|√|√|√|√|√|√|√|√|√|
|22.max_revenue|√|√|√|√|√|√|√|√|√|√|√|√|√|√|
|23.min_revenue|√|√|√|√|√|√|√|√|√|√|√|√|√|√|
|24.request_count|√|√|*●*|*●*|√|√|*●*|*●*|√|√|√|√|√|√|
|25.request_bid_success_count|√|√|*●*|*●*|√|√|*●*|*●*|√|√|√|√|√|√|
|26.request_bid_participated_count|√|√|*●*|*●*|√|√|*●*|*●*|√|√|√|√|√|√|
|27.register_count|√|√|√|√|√|√|*●*|*●*|√|√|√|√|√|√|
|28.new_visiter_count|√|√|√|√|√|√|*●*|*●*|√|√|√|√|√|√|
|29.valid_request_listen|√|√|√|√|√|√|√|√|√|√|√|√|√|√|
|30.request_listen|√|√|√|√|√|√|√|√|√|√|√|√|√|√|

h1. hive报表

h2. mediav_base.d_clickvalue

h3. 建表语句

！！！Note: 目前hive采用orcfile存在一个bug，在旧表中新加字段后，查找新字段会报错。
            但是，在实验的过程中发现，如果table使用了partition，这个bug就消失了，因此不会对以后在该表上进行字段扩展产生根本性的影响。
            另一个备选方案可以是，修改字段的时候，新建一张不同的表。
https://issues.apache.org/jira/browse/HIVE-5797

<pre><code class="sql">
CREATE TABLE IF NOT EXISTS mediav_base.d_clickvalue (
	hour                                INT                                                             COMMENT 'hour',
	geo_info                            STRUCT<country:INT, province:INT, city:INT, county:INT>         COMMENT 'geo info',
	publisher_id                        INT                                                             COMMENT 'publisher id',
	channel_id                        INT                                                             COMMENT 'channel id',
	adspace_id                        INT                                                             COMMENT 'adspace id',
	advertiser_id                     INT                                                             COMMENT 'advertiser id',
	campaign_id                       INT                                                             COMMENT 'campaign id',
	solution_id                       INT                                                             COMMENT 'solution id',
	banner_id                         INT                                                             COMMENT 'banner id',
	click_id                          BIGINT                                                          COMMENT 'banner_clcik id',  
	entity                              STRING                                                          COMMENT 'entity',
	solution_entity                     STRING                                                          COMMENT 'solution entity',
	device_info                         STRUCT<os:STRING,  browser:STRING, mobile:BOOLEAN>              COMMENT 'device info',
	domain_info                         STRUCT<name:STRING, hash:STRING>                                COMMENT 'domain info',
	adspace_info                        STRUCT<width:INT, height:INT, position:TINYINT>                 COMMENT 'adspace info',
	bidmode                             STRING                                                          COMMENT 'bid mode',
	exchanger                           STRING                                                          COMMENT 'exchanger id',

	click_count                         BIGINT                                                          COMMENT 'number of click',
	valid_click_count                   BIGINT                                                          COMMENT 'number of valid click',
	show_count                          BIGINT                                                          COMMENT 'number of show',
	valid_show_count                    BIGINT                                                          COMMENT 'number of valid show',
	view_count                          BIGINT                                                          COMMENT 'number of view',
	gross_order_count                   INT                                                             COMMENT 'number of gross order',
	realtime_gross_order_count          INT                                                             COMMENT 'number of realtime gross order',
        gross_order_price_sum               FLOAT                                                           COMMENT 'sum of gross order price',
        realtime_gross_order_price_sum      FLOAT                                                           COMMENT 'sum of realtime gross order price',
        page_view_count                     BIGINT                                                          COMMENT 'number of page view',
        landing_page_count                  BIGINT                                                          COMMENT 'number of landing page',
        bounce_count                        BIGINT                                                          COMMENT 'number of bounce',
        second_landing_page_count           BIGINT                                                          COMMENT 'number of 2nd landing page',
        fee_show_count                      BIGINT                                                          COMMENT 'number of CPM show',
        fee_click_count                     BIGINT                                                          COMMENT 'number of CPC click',
        inner_bid_success_count             BIGINT                                                          COMMENT 'number of inner successful bid',
        inner_bid_success_total             BIGINT                                                          COMMENT 'amount of inner successful bid',
        auction_price_total                 BIGINT                                                          COMMENT 'amount of auction price',
        auction_success_total               BIGINT                                                          COMMENT 'amount of successful auction price',
        winprice_total                      BIGINT                                                          COMMENT 'amount of winprice',
        revenue                             BIGINT                                                          COMMENT 'amount of fee',
        max_revenue                         BIGINT                                                          COMMENT 'max fee',
        min_revenue                         BIGINT                                                          COMMENT 'min fee',
        request_count                       BIGINT                                                          COMMENT 'number of request',
	request_bid_success_count           BIGINT                                                          COMMENT 'number of successful bid request',
	request_bid_participated_count      BIGINT                                                          COMMENT 'number of participating bid request',
	register_count                      BIGINT                                                          COMMENT 'number of register',
        new_visitor_count                   INT                                                             COMMENT 'number of new visitor'，

        front_labels                        ARRAY<INT>                                                      COMMENT 'this is dimension: front labels',
        dimension_ids                       ARRAY<INT>                                                      COMMENT 'this is dimension'
)
COMMENT 'hive data of click value'
PARTITIONED BY(date STRING)
CLUSTERED BY(hour) INTO 24 BUCKETS
STORED AS ORC;
</code>
</pre>

h2. mediav_base.d_clickvalue_ex

h3. 建表语句

<pre><code class="sql">
CREATE EXTERNAL TABLE IF NOT EXISTS mediav_base.d_clickvalue_ex (
     date                                STRING                                                          COMMENT 'date',
     hour                                INT                                                             COMMENT 'hour',
     geo_info                            STRUCT<country:INT, province:INT, city:INT, county:INT>         COMMENT 'geo info',
     publisher_id                        INT                                                             COMMENT 'publisher id',
     channel_id                        INT                                                             COMMENT 'channel id',
     adspace_id                        INT                                                             COMMENT 'adspace id',
     advertiser_id                     INT                                                             COMMENT 'advertiser id',
     campaign_id                       INT                                                             COMMENT 'campaign id',
     solution_id                       INT                                                             COMMENT 'solution id',
     banner_id                         INT                                                             COMMENT 'banner id',
     click_id                          BIGINT                                                          COMMENT 'banner_clcik id',  
     entity                              STRING                                                          COMMENT 'entity',
     solution_entity                     STRING                                                          COMMENT 'solution entity',
     device_info                         STRUCT<os:STRING,  browser:STRING, mobile:BOOLEAN>              COMMENT 'device info',
     domain_info                         STRUCT<name:STRING, hash:STRING>                                COMMENT 'domain info',
     adspace_info                        STRUCT<width:INT, height:INT, position:TINYINT>                 COMMENT 'adspace info',    
     bidmode                             STRING                                                          COMMENT 'bid mode',
     exchanger                           STRING                                                          COMMENT 'exchanger id',
 
     click_count                         BIGINT                                                          COMMENT 'number of click',
     valid_click_count                   BIGINT                                                          COMMENT 'number of valid click',
     show_count                          BIGINT                                                          COMMENT 'number of show',
     valid_show_count                    BIGINT                                                          COMMENT 'number of valid show',
     view_count                          BIGINT                                                          COMMENT 'number of view',
     gross_order_count                   INT                                                             COMMENT 'number of gross order',
     realtime_gross_order_count          INT                                                             COMMENT 'number of realtime gross order',
     gross_order_price_sum               FLOAT                                                           COMMENT 'sum of gross order price',
     realtime_gross_order_price_sum      FLOAT                                                           COMMENT 'sum of realtime gross order price',
     page_view_count                     BIGINT                                                          COMMENT 'number of page view',
     landing_page_count                  BIGINT                                                          COMMENT 'number of landing page',
     bounce_count                        BIGINT                                                          COMMENT 'number of bounce',
     second_landing_page_count           BIGINT                                                          COMMENT 'number of 2nd landing page',
     fee_show_count                      BIGINT                                                          COMMENT 'number of CPM show',
     fee_click_count                     BIGINT                                                          COMMENT 'number of CPC click',
     inner_bid_success_count             BIGINT                                                          COMMENT 'number of inner successful bid',
     inner_bid_success_total             BIGINT                                                          COMMENT 'amount of inner successful bid',
     auction_price_total                 BIGINT                                                          COMMENT 'amount of auction price',
     auction_success_total               BIGINT                                                          COMMENT 'amount of successful auction price',
     winprice_total                      BIGINT                                                          COMMENT 'amount of winprice',
     revenue                             BIGINT                                                          COMMENT 'amount of fee',
     max_revenue                         BIGINT                                                          COMMENT 'max fee',
     min_revenue                         BIGINT                                                          COMMENT 'min fee',
     request_count                       BIGINT                                                          COMMENT 'number of request',
     request_bid_success_count           BIGINT                                                          COMMENT 'number of successful bid request',
     request_bid_participated_count      BIGINT                                                          COMMENT 'number of participating bid request',
     register_count                      BIGINT                                                          COMMENT 'number of register',
     new_visitor_count                   INT                                                             COMMENT 'number of new visitor',

      
     front_labels                        ARRAY<INT>                                                      COMMENT 'this is dimension, 为了保证和历史数据兼容，只能将维度添加到现有表的最后',
     dimension_ids                       ARRAY<INT>                                                      COMMENT 'this is dimension'
)
COMMENT 'hive data of click value external'
ROW FORMAT DELIMITED
  FIELDS TERMINATED BY '9'
  COLLECTION ITEMS TERMINATED BY ','
  LINES TERMINATED BY '\n'
STORED AS TEXTFILE
LOCATION '/user/hadoop/hive/external/mediav_data.d_clickvalue_ex';
</code>
</pre>

h1. 工作流程

!hivetable.workflow.png!

p=. 整个工作流程如上图所示。

* 报表的生成包括两部分——小时计算和全天计算。小时计算主要针对只和dsp日志相关的指标，全天计算针对和sessionlog相关的指标，这样做的原因是dsplog的日志量很大，所以要分散到各个小时去完成。
* 我们根据dsp原始日志(或.u日志)的check point（/user/hadoop/check_point）来判定小时任务是否开始。每个小时计算任务之间无相关性，后一个任务不需要等待上一个任务的完成。
* 当全天和小时任务结果合并后，我们将它的结果写入hive，作为表mediav_base.d_clickvalue_ex的数据源，然后执行hive的load操作，最终将数据写入mediav_base.d_clickvalue。
* 中间结果文件格式：
** line: dim ~1~<TAB>dim ~2~<TAB>...<TAB><struct dim><TAB>...<TAB>dim ~n~<TAB>metric ~1~<TAB>metric ~2~<TAB>...<TAB>metric ~n~ 。
** struct dim: field ~1~,field ~2~,field ~3~
** 如果某个字段值为字符串，不包含引号。
* 本项目在hadoop上的路径为/user/hadoop/hive-tables
* 小时计算和全天计算的checkpoint路径为/user/hadoop/hive-tables/cp
** 小时路径 /user/hadoop/hive-tables/cp/hourly/<date>/[0-9]{2}.cp
** 全天路径 /user/hadoop/hive-tables/cp/daily/<date>.cp
* 小时计算某些维度需要根据数据库中信息进行计算，相关路径为/user/hadoop/hive-tables/dbcache/<date>/<hour>
* 小时计算和全天计算的结果路径
** 小时：/user/hadoop/hive-tables/output/daily/<date>
** 全天：/user/hadoop/hive-tables/output/hourly/<date><hour>
** 小时和全天合并结果：/user/hadoop/hive-tables/output/combined/<date>

h1. 使用示例

目前只在gw1dg部署了hcatalog, 因此现阶段请在该服务器使用

h2. 运行pig脚本的命令示例
<pre>
$pig10  -Dpig.additional.jars=$LIB_JARS:/opt/hive-0.11.0/lib/*.jar:/opt/hive-0.11.0/hcatalog/share/hcatalog/*.jar test.pig 
</pre>

示例pig脚本
<pre>
A = LOAD 'mediav_base.d_clickvalue' USING org.apache.hcatalog.pig.HCatLoader();
B = FOREACH A GENERATE date, os, SUM(clickCount);
C = LIMIT B 10;
DUMP C;
</pre>


h2. 使用HQL语句示例（目前支持四个getway：hd2dg,st3dg,gw1dg,qt1dg）

方法1：
不需要进入hive客户端，且将查询结果重定向到本地文件
hive -S -e "select * from (select publisher_id,channel_id,adspace_id,advertiser_id,campaign_id,solution_id,banner_id,sum(revenue) as a,max(max_revenue) as b,min(min_revenue) as c from mediav_base.d_clickvalue where date='2014-02-24' and solution_entity='galileo' group by publisher_id,channel_id,adspace_id,advertiser_id,campaign_id,solution_id,banner_id order by publisher_id,channel_id,adspace_id,advertiser_id,campaign_id,solution_id,banner_id) t where t.a>0;" > hive6.txt

方法2：
进入hive客户端,指定LOCAL输出到本地文件，不指定可以输出到hdfs hive用户的指定目录
INSERT OVERWRITE [LOCAL] DIRECTORY '/user/hive/hhh' 
SELECT 
                advertiser_id,exchanger,device_info.os,domain_info.name
                , device_info.mobile, device_info.browser
                , SUM(valid_show_count) AS `ns`
                , SUM(valid_click_count) AS `nc`
                , SUM(revenue) AS `adcost`
                , SUM(landing_page_count) AS `landingpage`
                , SUM(second_landing_page_count) AS `secondlp`
                FROM
                mediav_base.d_clickvalue
                WHERE
                date = '2014-06-05'
                AND solution_entity = 'galileo'
                GROUP BY advertiser_id,exchanger,device_info.os, device_info.mobile, device_info.browser,domain_info.name;

输出结果指定格式：
insert overwrite local directory './test-04'
row format delimited 
FIELDS TERMINATED BY '\t'
COLLECTION ITEMS TERMINATED BY ','
MAP KEYS TERMINATED BY ':'
select * from src;


h2. 使用sqoop示例：

详细参数请参考：http://sqoop.apache.org/docs/1.4.3/SqoopUserGuide.html

先使用hive将查询结果存储到hdfs：INSERT OVERWRITE DIRECTORY '/user/hadoop/sqoop-test/src' SELECT 
                advertiser_id,exchanger,device_info.os,domain_info.name
                , device_info.mobile, device_info.browser
                , SUM(valid_show_count) AS `ns`
                , SUM(valid_click_count) AS `nc`
                , SUM(revenue) AS `adcost`
                , SUM(landing_page_count) AS `landingpage`
                , SUM(second_landing_page_count) AS `secondlp`
                FROM
                mediav_base.d_clickvalue
                WHERE
                date = '2014-06-05'
                AND solution_entity = 'galileo'
                GROUP BY advertiser_id,exchanger,device_info.os, device_info.mobile, device_info.browser,domain_info.name;

再将上一步的结果导入相应的数据库表：sqoop export --connect jdbc:mysql://qt5dg.prod.mediav.com:3306/test --table zhanglei --username mediav_test -password "Mediav_test@2013" -m 10 --direct --fields-terminated-by '\001' --lines-terminated-by '\n' --export-dir /user/hadoop/sqoop-test/src

h1. 附录

h2. dsp竞价各价格关系图
!pricecomment.png!