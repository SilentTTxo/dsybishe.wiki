## 用户相关接口
### /api/user/login
***
登陆
***
#### 接受参数
|参数类型|参数名|
|------:|:-----|
|String|username|
|String|password|
***
#### 返回数据格式
* code ：0：失败 1：成功
* msg ：提示信息。
* userid ： 用户id

***
eg:
请求：

http://cvm.silenttt.top:8080/homemaking/api/user/login?username=TT&password=a132132  

返回：  

{"msg":"登录成功","code":1,"userid":2}

***

### /api/user/regist
***
注册
***
#### 接受参数
|参数类型|参数名|
|------:|:-----|
|String|username|
|String|password|
|String|img|
***
#### 返回数据格式
* code ：0：失败 1：成功
* msg ：提示信息。

***
请求：

http://cvm.silenttt.top:8080/homemaking/api/user/regist?username=TT&password=a132132&img=https://pic2.zhimg.com/c323c1114d5b75bd021c326a34d09d01_xl.jpg

返回：

{"msg":"用户名已存在","code":0}

***
### /api/user/getAll
***
获取所有用户
***
#### 接受参数
|参数类型|参数名|
|------:|:-----|
***
#### 返回数据格式
* code ：0：失败 1：成功
* user ：用户json数组。

***
请求：

http://cvm.silenttt.top:8080/homemaking/api/user/getAll

返回：

{"code":1,"user":[{"password":"a132132","img":"https://pic2.zhimg.com/7549aca1e238c450bbf75063f3a295dd_im.png","money":0,"id":2,"power":-1,"username":"TT"}]}

***
## 商品相关接口
### /api/goods/getAll
***
获取所有商品
***
#### 接受参数
|参数类型|参数名|
|------:|:-----|
***
#### 返回数据格式
* code ：0：失败 1：成功
* goods ：商品数组。

***
eg:
请求：

http://cvm.silenttt.top:8080/homemaking/api/goods/getAll

返回：  

{"code":1,"goods":[{"img":"xxx","des":"又香又甜","isSell":0,"price":2,"name":"西瓜","id":1}]}

***
### /api/goods/searchByName（bug）
***
按商品名字关键字查询
***
#### 接受参数
|参数类型|参数名|
|------:|:-----|
|String|name|
***
#### 返回数据格式
* code ：0：失败 1：成功
* goods ：商品数组。

***
eg:
请求：

http://cvm.silenttt.top:8080/homemaking/api/goods/searchByName?name= 西

返回：  

{"code":1,"goods":[{"img":"xxx","des":"又香又甜","isSell":0,"price":2,"name":"西瓜","id":1}]}

***
### /api/goods/add
***
新增商品
***
#### 接受参数
|参数类型|参数名|
|------:|:-----|
|String|name|
|String|price|
|String|des|
|String|img|
|int|isSell|
***
isSell：0：未上架 1：上架
#### 返回数据格式
* code ：0：失败 1：成功

***
eg:
请求：

http://cvm.silenttt.top:8080/homemaking/api/goods/add?name=西瓜&price=2.50&img=xxx&des=又香又甜&isSell=0

返回：  

{"code":1}

***