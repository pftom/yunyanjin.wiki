## `POST` /users/change-password/

用户修改密码。

### Example input

```json
{
    "old_password": "旧密码",
    "new_password": "新密码"
}
```

### Example output *(Status 200 OK)*

```json
{
    "changed": true
}
```

### Example output *(Status 403 FORBIDDEN)*

```json
{
    "error": "旧密码错误"
}
```
