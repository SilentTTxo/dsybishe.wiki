### /api/user/login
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