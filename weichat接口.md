###快捷导航:   
* [新建活动](weichat接口/#新建活动)   
* [查询活动参与者的详细信息](weichat接口/#查询活动参与者的详细信息)   
* [新建跳转活动](weichat接口/#新建跳转活动)  
* [新建推送文本消息](weichat接口/#新建推送文本消息)   
* [新建推送图文消息](weichat接口/#新建推送图文消息)   
* [查询活动](weichat接口/#查询活动)   
* [查询推送信息](weichat接口/#查询推送信息)   
* [禁用或启用该活动](weichat接口/#禁用或启用该活动)   
* [禁用或启用该推送消息](weichat接口/#禁用或启用该推送消息)   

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
|file|true|file|活动压缩文件:格式为zip|

###查询活动参与者的详细信息   
**url:**   
vps1.taoware.com/activity/{activity_id}/wcUsers   
**示例url:**   
vps1.taoware.com/activity/1396/wcUsers   
**请求方式:**   
GET   
**url params:**   
offset:第几页(如不填这两个参数则视为普通查询)   
limit:每页显示条数    
**返回:**   
```json
[
    {
        "id": 1407,
        "openId": "oKQu3sw532uqxYrdsRIfX6nnWajw",
        "nickname": "宋搏黄",
        "sex": "女",
        "city": "",
        "province": "",
        "country": "中国",
        "unionId": "o4Ss8uG0GwIVNHHAs5yBQT8xxpcI"
    },
    {
        "id": 1408,
        "openId": "oKQu3s-AdJT8RmIkkyLOrpMhgFc0",
        "nickname": "bigezhang",
        "sex": "男",
        "city": "",
        "province": "上海",
        "country": "中国",
        "unionId": "o4Ss8uMw0Wmq796SyV8SxQsn4zMI"
    }
]
```

###新建跳转活动   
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
|type|true|String|url|
|description|true|Stirng|活动描述|
|startDate|true|Stirng|活动开始日期,格式为:2015-7-3|
|endDate|true|Stirng|活动结束日期,格式为:2015-7-3|
|url|true|file|要跳转的链接,比如:https://www.baidu.com/|

###新建推送文本消息  
**url:**   
vps1.taoware.com/message  
**请求方式:**   
POST   
**url params:**   
无.   
**数据提交方式:**   
form-data   
**参数:**   

| 参数名      | 是否必填  | 类型  |说明   |
|:-------------:|:-------------:|:-----:|:-----:|
|type|true|String|文本消息类型:text|
|content|true|String|消息内容|
|menuName|true|Stirng|菜单名|
|startDate|true|Stirng|活动开始日期,格式为:2015-7-3|
|endDate|true|Stirng|活动结束日期,格式为:2015-7-3|

###新建推送图文消息  
**url:**   
vps1.taoware.com/message  
**请求方式:**   
POST   
**url params:**   
无.   
**数据提交方式:**   
form-data   
**参数:**   

| 参数名      | 是否必填  | 类型  |说明   |
|:-------------:|:-------------:|:-----:|:-----:|
|type|true|String|图文消息的类型为:news|
|content|true|String|消息主要内容|
|menuName|true|Stirng|菜单名|
|startDate|true|Stirng|活动开始日期,格式为:2015-7-3|
|endDate|true|Stirng|活动结束日期,格式为:2015-7-3|
|url|true|String|点击图文消息跳转的链接|
|picUrl|true|String|图文消息展示图片的url|
|title|true|String|图文消息标题|

###查询活动  
**url:**   
vps1.taoware.com/activity  
**请求方式:**   
GET   
**url params:**   
可选:  
不填:查询全部  
id:查询指定id的活动  
type:根据活动类型查询活动  
offset:第几页(如不填这两个参数则视为普通查询)   
limit:每页显示条数    
   
###查询推送信息  
**url:**   
vps1.taoware.com/message  
**请求方式:**   
GET   
**url params:**   
可选:  
不填:查询全部  
id:查询指定id的推送消息  
type:根据推送消息类型查询活动(news:图文,text:文本)  
offset:第几页(如不填这两个参数则视为普通查询)   
limit:每页显示条数    

###禁用或启用该活动   
**url:**   
vps1.taoware.com/activity/{id}/disable   
**请求方式:**   
GET   
**url params:**   
无   

###禁用或启用该推送消息   
**url:**   
vps1.taoware.com/message/{id}/disable   
**请求方式:**   
GET   
**url params:**   
无   

