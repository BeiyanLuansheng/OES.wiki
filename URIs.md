| 功能 | 描述 | URI       | RequestBody参数 |
| ---- | ----- | --------- | --------------- |
| 注册 | 发起注册 | `/register` | `email`    |
|      | 忘记密码，获取验证码以重新设置密码  | `/forget` |   `email`     |
|      | 验证验证码  |  `/verification`   |   `email`<br/> `verification` 验证码 |
| 登录 | 登录  |  `/login`   |   `email`, `password`  |
