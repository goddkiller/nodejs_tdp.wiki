###购物车代码

	<script type="text/javascript">
	var _mvq = _mvq || [];
	_mvq.push(['$setAccount', 'm-6-0']);
	_mvq.push(['$setGeneral', 'cartview', '',  '',  '']);
	_mvq.push(['$logConversion']);
	(function() {
	    var mvl = document.createElement('script');
	    mvl.type = 'text/javascript'; mvl.async = true;
	    mvl.src = 'http://static.mediav.com/mvl.js';
	    var s = document.getElementsByTagName('script')[0];
	    s.parentNode.insertBefore(mvl, s); 
	})();   
	</script>
	<script type="text/javascript">
	var _mvq = _mvq || [];

	_mvq.push(['$setGeneral', 'cartview', '',  '',  '']);
	_mvq.push(['$addGoods',  /*分类id*/ '', /*品牌id*/ '', /*商品名称*/ '',/*商品ID*/ '',/*商品售价*/ '', /*商品图片url*/ '', /*分类名*/ '', /*品牌名*/ '', /*商品库存状态1或是0*/ '', /*网络价*/ '',/*收藏人数*/'', /*商品下架时间*/'']);
	_mvq.push(['$logData']);</script>

###推荐布码（在有核心代码的基础上）

	<script type="text/javascript">
	var _mvq = _mvq || [];
	_mvq.push(['$setGeneral', 'recommend', '',  '',  '']);
	_mvq.push(['$addItem',  /*推荐商品id，多件以逗号分割*/ '']);
	_mvq.push(['$logData']);</script>
