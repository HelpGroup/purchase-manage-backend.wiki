# 接口api

## 登录

### 方法
POST
### 路径
/login
### 数据
username: "lsy"  
password: "123456"
### 返回
* 返回码:200 成功
  格式:
```
{
  "status": 1,
  "message": null,
  "token": "o2ENqUrV9XaPeoBjiHsc",
  "result": null,
  "resultSet": null,
  "item": {
    "id": 3,
    "username": "lsy",
    "roleId": 1
  }
}
```
* 返回码:400 参数错误
* 返回码:422 用户名或者密码错误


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

## 获取用户

### 方法
GET
### 路径
/user/{{id}}
### 返回
* 返回码:200 成功
  格式:
```
{
   status:1,
   message:"",
   item:{
      id:1,
      username:"lsy",
      roleId:1
   }
}
```
* 返回码:404 用户不存在

## 获取用户列表

### 方法
GET
### 路径
/user
### 返回
* 返回码:200 成功
  格式:
```
{
  status:1,message:"",
  item:[
      {id:1,username:"lsy",roleId:1},
      {id:"",username:"",roleId:""}
  ]
}
```

## 删除用户

### 方法
DELETE
### 路径
/user/{{id}}
### 返回
* 返回码:200 成功
  格式:{status:1,message:""}
* 返回码:403 没有删除权限
* 返回码:404 用户不存在

## 修改用户密码

### 方法
PATCH
### 路径
/user/{{id}}
### 数据 
password: ""
### 返回
* 返回码:200 成功
  格式:{status:1,message:""}
* 返回码:400 参数错误
* 返回码:404 用户不存在

## 获取菜品大类列表

### 方法
GET
### 路径
/category
### 返回
* 返回码:200 成功
  格式:
```
{ "status": 1,
  "message": null,
  "result": null,
  "resultSet": null,
  "item": [
    {
      "id": 1,
      "name": "蔬菜",
      "ingredientList": null
    },
    {
      "id": 2,
      "name": "海产",
      "ingredientList": null
    }
  ]
}
```

## 修改菜品大类名称

### 方法
PATCH
### 路径
/category/{{id}}
### 数据 
name: ""
### 返回
* 返回码:200 成功
  格式:修改成功的时候{status:1,message:""}
  格式:修改失败的时候{status:0,message:"修改失败"}
* 返回码:400 参数错误
* 返回码:404 菜品大类不存在

## 删除菜品大类

### 方法
DELETE
### 路径
/category/{{id}}
### 返回
* 返回码:200 成功
  格式:{status:1,message:""}
  格式:删除失败的时候{status:0,message:""}
* 返回码:404 菜品大类不存在

## 创建新菜品大类

### 方法
POST
### 路径
/category
### 数据
name: "蔬菜"  
### 返回
* 返回码:200 成功
  格式:成功{status:1,message:""}
  格式:创建失败的时候{status:0,message:""}
* 返回码:400 参数错误
* 返回码:422 菜品大类已存在

## 创建新菜品

### 方法
POST
### 路径
/category/{id}/ingredient
### 数据
```
{
  "name": "基围虾",
  "unit": "g"
}
```
### 返回
* 返回码:200 成功
  格式:成功{status:1,message:""}
  格式:创建失败的时候{status:0,message:""}
* 返回码:400 参数错误
* 返回码:422 菜品已存在

## 删除菜品

### 方法
DELETE
### 路径
/category/{id}/ingredient/{id}
### 返回
* 返回码:200 成功
  格式:{status:1,message:""}
  格式:删除失败的时候{status:0,message:""}
* 返回码:404 菜品不存在

## 修改菜品

### 方法
PATCH
### 路径
/category/{id}/ingredient/{id}
### 数据 
```
{
  "name": "牡蛎",
  "unit": ""
}
```
### 返回
* 返回码:200 成功
  格式:修改成功的时候{status:1,message:""}
  格式:修改失败的时候{status:0,message:"修改失败"}
* 返回码:400 参数错误
* 返回码:404 菜品不存在

## 获取菜品大类下属菜品的列表

### 方法
GET
### 路径
/category/{id}/ingredient
### 返回
* 返回码:200 成功
  格式:
```
{
  "status": 1,
  "message": null,
  "result": null,
  "resultSet": null,
  "item": [
      {
        "id": 4,
        "name": "基围虾",
        "unit": "g",
        "categoryId": 2
      },
      {
        "id": 5,
        "name": "牡蛎",
        "unit": "g",
        "categoryId": 2
      }
    ]
}
```

## 获取用于采购需求录入的菜品列表

### 方法
GET
### 路径
/amount/branch/{date}    //date格式:yyyy-mm-dd,例:2015-09-17
### 返回
* 返回码:200 成功
  格式:
```
{
  "status": 1,
  "message": null,
  "item": {
    "lock": false,
    "categories": [
      {
        "id": 2,
        "name": "海产品",
        "ingredientList": [
          {
            "id": 4,
            "name": "基围虾",
            "unit": "g",
            "categoryId": 2,
            "amount": 30
          },
          {
            "id": 5,
            "name": "牡蛎",
            "unit": "g",
            "categoryId": 2,
            "amount": 20
          }
        ]
      },
      {
        "id": 6,
        "name": "熟食类",
        "ingredientList": []
      },
      {
        "id": 7,
        "name": "肉类",
        "ingredientList": [
          {
            "id": 6,
            "name": "猪肉",
            "unit": "g",
            "categoryId": 7,
            "amount": 0
          },
          {
            "id": 21,
            "name": "测试品种2",
            "unit": "k",
            "categoryId": 7,
            "amount": 0
          }
        ]
      }
    ]
  }
}
```
* 说明
返回的json数据最外层的status，1表示未截单，2表示已截单，截单时附带message:"本日已经截单",若status大于2，则为数据错误

## 将采购需求录入的结果保存

### 方法
PUT
### 路径
/amount/branch/{date}
### 数据
```
{
  "categories":[] //此处只要将获取方法返回的结果中的item的值添加数量后放入
                  //即此处数据的格式是json数组，且与item的值相同
}
```
### 返回
* 返回码:200 成功
  格式:修改成功的时候{status:1,message:""}
  格式:修改失败的时候{status:0,message:""}

## 获取汇总列表

### 方法
GET
### 路径
/amount/admin/{date}     //date格式:yyyy-mm-dd,例:2015-09-17
### 返回
* 返回码:200 成功
  格式:
```
{
  "status": 2,
  "message": "本日已经截单",
  "item": {
    "lock": false
    "categories": [
      {
        "id": 1,
        "name": "蔬菜",
        "ingredientList": []
      },
      {
        "id": 2,
        "name": "海产品",
        "ingredientList": [
          {
            "id": 4,
            "name": "基围虾",
            "unit": "g",
            "categoryId": 2,
            "amount": 40,
            "amounts": [
              {
                "id": 12,
                "ingredientId": 4,
                "userId": 2,
                "amount": 30
              },
              {
                "id": 14,
                "ingredientId": 4,
                "userId": 3,
                "amount": 10
              }
            ]
          },
          {
            "id": 5,
            "name": "牡蛎",
            "unit": "g",
            "categoryId": 2,
            "amount": 70,
            "amounts": [
              {
                "id": 13,
                "ingredientId": 5,
                "userId": 2,
                "amount": 20
              },
              {
                "id": 15,
                "ingredientId": 5,
                "userId": 3,
                "amount": 50
              }
            ]
          }
        ]
      }
    ]
  }
}
```
* 说明
返回的json数据最外层的status，1表示未截单，2表示已截单，截单时附带message:"本日已经截单",若status大于2，则为数据错误

## 获取某日截单是否截单

### 方法
GET
### 路径
/status/admin/{date}
### 返回
* 返回码:200 成功
  格式:{"status":"2","message":"本日已经截单"}

## 截单

### 方法
PATCH
### 路径
/amount/admin/{date}
### 参数
```
{
  "lock": true
}
```
### 返回
* 返回码:200 成功
  格式:{"status":"1","message":"截单成功"}
      {"status":"2","message":"本日已经截单"}
* 返回码:403  表示该日不能操作

## 获取金额输入界面初始数据

### 方法
GET
### 路径
/charge/admin/{date}
### 返回
* 返回码:200 成功
  格式:
```
{
  "status": 2,
  "message": "本日已经截单",
  "item": {
    "lock": false
    "categories": [
      {
        "id": 1,
        "name": "蔬菜",
        "ingredientList": []
      },
      {
        "id": 2,
        "name": "海产品",
        "ingredientList": [
          {
            "id": 4,
            "name": "基围虾",
            "unit": "g",
            "categoryId": 2,
            "amount": 40,
            "amounts": [
              {
                "id": 12,
                "ingredientId": 4,
                "userId": 2,
                "amount": 30,
                "actualBuy": 0,
                "totalCharge": 0
              },
              {
                "id": 14,
                "ingredientId": 4,
                "userId": 3,
                "amount": 10,
                "actualBuy": 0,
                "totalCharge": 0
              }
            ]
          },
          {
            "id": 5,
            "name": "牡蛎",
            "unit": "g",
            "categoryId": 2,
            "amount": 70,
            "amounts": [
              {
                "id": 13,
                "ingredientId": 5,
                "userId": 2,
                "amount": 20,
                "actualBuy": 0,
                "totalCharge": 0
              },
              {
                "id": 15,
                "ingredientId": 5,
                "userId": 3,
                "amount": 50,
                "actualBuy": 0,
                "totalCharge": 0
              }
            ]
          }
        ]
      }
    ]
  }
}

```
* 返回码:403  没有权限
* 说明 1表示正常可录入，2表示为截单，3表示已经录入完成

## 录入金额

### 方法
PATCH
### 路径
/charge/admin/{date}
### 数据
```
{
  "status": 2,
  "message": "本日已经截单",
  "item": {
    "lock": false
    "categories": [
      {
        "id": 1,
        "name": "蔬菜",
        "ingredientList": []
      },
      {
        "id": 2,
        "name": "海产品",
        "ingredientList": [
          {
            "id": 4,
            "name": "基围虾",
            "unit": "g",
            "categoryId": 2,
            "amount": 40,
            "amounts": [
              {
                "id": 12,
                "ingredientId": 4,
                "userId": 2,
                "amount": 30,
                "actualBuy": 0,
                "totalCharge": 0
              },
              {
                "id": 14,
                "ingredientId": 4,
                "userId": 3,
                "amount": 10,
                "actualBuy": 0,
                "totalCharge": 0
              }
            ]
          },
          {
            "id": 5,
            "name": "牡蛎",
            "unit": "g",
            "categoryId": 2,
            "amount": 70,
            "amounts": [
              {
                "id": 13,
                "ingredientId": 5,
                "userId": 2,
                "amount": 20,
                "actualBuy": 0,
                "totalCharge": 0
              },
              {
                "id": 15,
                "ingredientId": 5,
                "userId": 3,
                "amount": 50,
                "actualBuy": 0,
                "totalCharge": 0
              }
            ]
          }
        ]
      }
    ]
  }
}

```
### 返回
* 返回码 200 成功
  格式:{"status":"1","message":""}

## 汇总csv

### 方法
GET
### 路径
/amount/{date}/csv
### 返回
csv文件

## 金额csv

### 方法
GET
### 路径
/charge/admin/{date}/csv
### 返回
csv文件