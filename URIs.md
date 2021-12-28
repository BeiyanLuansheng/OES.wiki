| 功能 | 描述 | URI       | 方法 | RequestBody参数 |
| ---- | ----- | --------- | ----- | --------------- |
| 注册 | 发起注册 | `/register` | post | `email`    |
|      | 忘记密码，获取验证码以重新设置密码  | `/forget` | post | `email`     |
|      | 验证验证码  |  `/verification`   | post |  `email`<br/> `verification` 验证码 |
| 登录 | 登录  |  `/login`   | post | `email`, `password`  |
