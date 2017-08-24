## `POST` /users/login/

用户登录。

### Example input

```json
{
    "username": "tom",
    "password": "example"
}
```

### Example output *(Status 200 OK)*

```json
{
    "username": "tom",
    "token": "077cf3542d9593296eae39bcea6afc29c8d9d9b9"
}
```

- `token`：该用户所持有的密钥。某些API需要在header中添加密钥认证。

### Example output *(Status 400 BAD REQUEST)*

```json
{
    "non_field_errors": [
        "无法使用提供的认证信息登录。"
    ]
}
```

这说明用户名或密码不正确。