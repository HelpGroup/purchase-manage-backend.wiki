# 接口api

## 登录

### 方法
POST
### 路径
/login
### 数据
username: "admin"  
password: ""
### 返回
* 返回码:200 成功
  格式:{status:1,message:""}
* 返回码:400 参数错误
* 返回码:401 用户名或者密码错误

## 创建新用户

### 方法
POST
### 路径
/user
### 数据
username: "admin"  
password: ""
### 返回
* 返回码:200 成功
  格式:{status:1,message:""}
* 返回码:400 参数错误
* 返回码:422 用户已存在