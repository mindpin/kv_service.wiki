key-value 存储服务旧版本API说明 https://github.com/mindpin/problems/wiki/issue-18-key-value-web%E5%AD%98%E5%82%A8%E6%9C%8D%E5%8A%A1

以下是修改了认证方式的新版的说明

1 用户使用该服务通过一个唯一的 token 字符串来确认身份

2 用户可以进行以下几种 HTTP 请求：

key-value.4ye.me

```
POST 请求
url: /write
params:
  token: 对应用户的token，服务端根据此串找到对应用户。
  scope: scope名称，可以为空，为空（'' 或 nil）时也对应一个特殊scope。
  key: key名称
  value: 值
处理方法：
  服务端根据token找到对应用户，在该用户的数据中，对应的 scope 下面，将value写入指定的key。如果key本身已存在，则覆盖数据。
```

```
GET 请求
url: /read
  token: 对应用户的token，服务端根据此串找到对应用户。
  scope: scope名称，可以为空，为空（'' 或 nil）时也对应一个特殊scope。
  key: key名称
处理方法：
  服务端根据token找到对应用户，在该用户的数据中，对应的 scope 下面，取出指定的key的value
```