

###推荐商品布码

为了获取推荐的商品，需要在页面上部署代码，回传推荐商品的id给mediav

	<script>
	var _mvq = window._mvq || [];
	window._mvq = _mvq;
	_mvq.push([ '$setAccount', 'm-9-1' ]);
	_mvq.push([ '$logConversion' ]);
	(function() {
		var mvl = document.createElement('script');
		mvl.type = 'text/javascript';
		mvl.async = true;
		mvl.src = 'http://material.mediav.com/bjjs/mba_ka.js';
		var s = document.getElementsByTagName('script')[0];
		s.parentNode.insertBefore(mvl, s);
	})();
	_mvq.push([ '$setGeneral', 'recommend', '', '', '' ]);
	_mvq.push([ '$addItem', '', '推荐商品id','', '', '' ]);//多个商品id以逗号分隔
	_mvq.push([ '$logData' ]);
	</script>
推荐的多个商品间以逗号分割。代码装在页面&lt;/body&gt;之前。部署在有推荐商品的页面上，例如单品详情页面。

###对接mediav产品库

除了布码之外，还需要对接mediav产品库才能够完成创意的自动组装等。

关于产品库，更多请见http://bbs.fenxi.com/forum.php?mod=forumdisplay&fid=52

	