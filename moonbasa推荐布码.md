###推荐商品布码
	<script>
	var _mvq = window._mvq || [];
	window._mvq = _mvq;
	_mvq.push([ '$setAccount', 'm-9-1' ]);
	_mvq.push([ '$logConversion' ]);
	(function() {
		var mvl = document.createElement('script');
		mvl.type = 'text/javascript';
		mvl.async = true;
		mvl.src = 'http://misc.360buyimg.com/lib/js/2012/mvl.js';
		var s = document.getElementsByTagName('script')[0];
		s.parentNode.insertBefore(mvl, s);
	})();
	_mvq.push([ '$setGeneral', 'recommend', '', '', '' ]);//多个商品id以逗号分隔
	_mvq.push([ '$addItem', '', '推荐商品id','', '', '' ]);
	_mvq.push([ '$logData' ]);
	</script>
推荐的多个商品间以逗号分割。代码装在页面&lt;/bodygt;之前
建议安装在单品页面上

	