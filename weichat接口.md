###快捷导航:   
* [新建活动](weichat接口/#新建活动)   

###新建活动  
**url:**   
vps1.taoware.com/activity  
**请求方式:**   
POST   
**url params:**   
无.   
**数据提交方式:**   
form-data   
**参数:**   

| 参数名      | 是否必填  | 类型  |说明   |
|:-------------:|:-------------:|:-----:|:-----:|
|name|true|String|决定菜单名|
|type|true|String|活动类型:游戏,广告..|
|description|true|Stirng|活动描述|
|startDate|true|Stirng|活动开始日期,格式为:2015-7-3|
|endDate|true|Stirng|活动结束日期,格式为:2015-7-3|
|file|false|file|活动压缩文件:格式为zip|