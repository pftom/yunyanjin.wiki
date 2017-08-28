## `POST` /orders/new

创建新订单。

### Example input

```json
{
    "destination": "地址",
    "phone": "电话"
}
```

### Example output *(Status 201 CREATED)*

```json
{
    "order_id": "823a508c446f46159d6a1d80c6f1df99"
}
```

返回的是订单编号。

### Example input *(Status 400 BAD REQUEST)*

```json
{
    "error": "购物车为空，无法操作"
}
```