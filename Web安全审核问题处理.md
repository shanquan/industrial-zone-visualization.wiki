## 简述
1. 密码明文传输问题改为前端统一进行MD5加密（32位小写，示例：38a77aa456fc813af07bb428f2363c8d）处理后再传给后端。
2. 找回密码，无论是否发送重置邮件，效果相同。防止第三方通过此功能嗅探系统用户信息

注： 需后端接口修改发布后，前端和客户端再修改发布

### 后端修改方案
假定明文密码A，经过加密方式P加密一次后的密文为A1， A1再经过相同加密方式P加密一次后的密文是A2.
1. `login`,`resetPwd`,`changePwd`接口密码校验时，假定`pwdParam`为接口参数中的密码，`pwdDb`为用户表中存储的密码数据(已加密)，按以下兼容逻辑处理：
```
if(pwdParam == pwdDb){ // pwdParam=A1, pwdDb=A1
    return true
}else if(P(pwdParam) == pwdDb){ // pwdParam=A, pwdDb = A1 或 pwdParam=A1, pwdDb=A2
    return true
}else if(P(P(pwdParam)) == pwdDb){ // pwdParam=A, pwdDb = A2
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
1. `main.js`中设置`salt: 'BYD'`
2. `login`,`resetPwd`,`changePwd`,`mesSysUser.vue`添加password传参加密，代理示例：
```js
import {MD5} from 'crypto-js';
//...
password: MD5(this.form.pwd+this.$root.salt).toString()
//...


