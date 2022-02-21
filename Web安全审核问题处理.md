## 简述
1. 密码明文传输问题改为前端统一进行MD5加密（32位小写，示例：38a77aa456fc813af07bb428f2363c8d）处理后再传给后端。
2. 找回密码，无论是否发送重置邮件，效果相同。防止第三方通过此功能嗅探系统用户信息

注： 需后端接口修改发布后，前端和客户端再修改发布

### 后端修改方案
1. `login`,`resetPwd`,`changePwd`接口密码校验时，假定`pwdParam`为接口参数中的密码，`pwdDb`为用户表中存储的密码数据，按以下兼容逻辑处理：
```
if(pwdParam == pwdDb){
    return true
}else if(pwdParam == MD5(pwdDb)){
    // 修改用户的密码为MD5处理后的密码
    return true
}else if(MD5(pwdParam) == pwdDb){
    return true
}else{ 
    return false
}
```
2. `sendResetMail`接口修改：
- 去掉email参数
- baseUrl参数修改，subpath（flames-web）由前端传入，不在后端写死，兼容其他系统
传参示例：
```json
{
    "baseUrl": "http://10.12.5.188:20003/flames-web/",
    "workNo": "1211333"
}
```
返回结果修改，无论workNo是否存在以及是否有设置email,sendResetMail接口均返回:
```json
{
    RESULT: "PASS"
}
```

### 前端代码修改
详见[commit-795936c7](http://10.12.5.188:10023/appdev/interview/commit/795936c78cb0cdc4baff14937bc68e2ef75be385)和[commit-ead5f2a0](http://10.12.5.188:10023/appdev/interview/commit/ead5f2a05237fc878f394867fd6ce6e8fed2a56b)


