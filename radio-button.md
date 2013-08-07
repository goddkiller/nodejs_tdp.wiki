Radio Button
___

###快速初始化
	
	<div data-type="radio-group">
		<label for="student"><input id="" type="radio" name="role" value="1" checked="checked" />学生</label> 
		<label for="teacher"><input id="" type="radio" name="role" value="2" />教师</label> 
		<label for="admin"><input id="" type="radio" name="role" value="3" />管理员</label>
	</div>

只要在div上加上data-type，radio组件会自动的根据这个div内的radio进行初始化。

####手动初始化

	$('input[type=radio]').radio();

对需要初始化的el，执行.radio();

###api

#####val

	var value = $('input[type=radio]').radio('val');

返回选中的radio button的value

	$('input[type=radio]').radio('val', 'valueOfRadio');

选中value与参数相同的radio button，同时触发绑定在$('input[type=radio]')上的change事件

###事件

####'change'

	$('input[type=radio]').on('change', function (evt, val, oldVal) {});

onChange事件可以绑定在radio上。

evt：Event

val：所选中的val

oldVal：之前的checked的val


	


	
