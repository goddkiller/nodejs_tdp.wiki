全页面布码

	<script type="text/javascript">
	var _mvq = _mvq || [];
	_mvq.push(['$setAccount', 'm-xxx-0']);
	_mvq.push(['$logConversion']);
	(function() {
		var mvl = document.createElement('script');
		mvl.type = 'text/javascript'; mvl.async = true;
		mvl.src = ('https:' == document.location.protocol ? 'https://static-ssl.mediav.com/mvl.js' : 'http://static.mediav.com/mvl.js');
		var s = document.getElementsByTagName('script')[0];
		s.parentNode.insertBefore(mvl, s); 
	})();	
	</script>

单品页面(酒店详情页)

	<script type="text/javascript">
	var _mvq = _mvq || [];
	_mvq.push(['$setAccount', 'm-xxx-0']);
	_mvq.push(['$setGeneral', 'goodsdetail']);
	_mvq.push(['$logConversion']);
	_mvq.push(['$addGoods',  /*分类id*/ '', /*品牌id*/ '', /*酒店名称(必填)*/ '',/*酒店ID(必填)*/ '',/*酒店价格(必填)*/ '', /*酒店图片url*(必填)/ '', /*评分*/ '', /*品牌名*/ '', /*酒店库存状态1或是0*/ '', /*网络价*/ '',/*收藏人数*/ '', /*商品下架时间*/ '']);
	_mvq.push(['$logData']);
	</script>

