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
### /api/goods/searchByName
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
### /api/goods/isSell
***
修改商品是否上架
***
#### 接受参数
|参数类型|参数名|
|------:|:-----|
|int|id|
|int|isSell|
***
isSell：0：未上架 1：上架
#### 返回数据格式
* code ：0：失败 1：成功

***
eg:
请求：

http://cvm.silenttt.top:8080/homemaking/api/goods/isSell?id=1&isSell=1

返回：  

{"code":1}

***
### /api/goods/searchByType
***
按照商品类别查询
***
#### 接受参数
|参数类型|参数名|
|------:|:-----|
|String|type|
***
#### 返回数据格式
* code ：0：失败 1：成功
* goods ：商品数组。

***
eg:
请求：

http://cvm.silenttt.top:8080/homemaking/api/goods/searchByType?type=小时工

返回：  

{"code":1,"goods":[{"img":"xxx","address":"重庆市江北区","des":"又香又甜","isSell":0,"price":2.5,"sex":"女","name":"将哥","id":1,"goodstype":"小时工","age":22}]}

***
### /api/goods/getType
***
获取商品类别列表
***
#### 接受参数
|参数类型|参数名|
|------:|:-----|
***
#### 返回数据格式
* code ：0：失败 1：成功
* type ：列表数组。

***
eg:
请求：

http://cvm.silenttt.top:8080/homemaking/api/goods/getType

返回：  

{"types":[{"id":0,"type":"小时工"}],"code":1}

***
## 订单相关接口
### /api/goodsOrder/getUserOrder
***
返回用户订单
***
#### 接受参数
|参数类型|参数名|
|------:|:-----|
***
#### 返回数据格式
* code ：0：失败 1：成功
* goods ： 订单列表

***
eg:
请求：

http://cvm.silenttt.top:80800/homemaking/api/goodsOrder/getUserOrder

返回：  

{"code":1,"goods":[{"uid":2,"price":2.5,"goods":1,"id":2,"state":0,"sumprice":10,"ordertype":"充钱"}]}

***
### /api/goodsOrder/addByUser
***
用户新增订单
***
#### 接受参数
|参数类型|参数名|
|------:|:-----|
|String|orderType|
|double|price|
|int|sum|
|int|goods|
***
#### 返回数据格式
* code ：0：失败 1：成功

***
eg:
请求：

http://cvm.silenttt.top:80800/homemaking/api/goodsOrder/addByUser?orderType=充钱&price=2.5&sum=10&goods=1

返回：  

{"code":1}

***
## 通用接口
### /api/picUpload
***
上传文件
***
#### 接受参数
|参数类型|参数名|
|------:|:-----|
|file|文件|
***
#### 返回数据格式
* fileUrl ：文件地址（相对地址）。

***
eg:
请求：

http://cvm.silenttt.top:8080/homemaking/api/picUpload

返回：  

{
  "fileUrl": "/homemaking/upload/Desert.jpg"
}

***