## `POST` /users/register

用户注册。

### Example input

```json
{
    "username": 12345678,
    "password": "example"
}
```

### Example output *(Status 201 CREATED)*

```json
{
    "password": "pbkdf2_sha256$30000$eciSESfxMa7d$7MQvhIC0XT1nl/yzilDqIEVhHjs4DP7YENuxBtjGzmc=",
    "username": "tomhuang"
}
```

- `password`：加密后的密码；
- `username`：所创建用户的手机号。