## `GET` /orders/

获取订单列表。

### Example output *(Status 200 OK)*

```json
[
    {
        "destination": "address",
        "items": [
            {
                "item": {
                    "description": "公鸡",
                    "id": 1,
                    "price": "158.00",
                    "product": 1,
                    "stock": 100,
                    "unit": "只"
                },
                "quantity": 2
            }
        ],
        "order_id": "cdbb30d2-92bd-457b-8db6-812cf841581b",
        "phone": "123456",
        "status": "P"
    },
    {
        "destination": "address",
        "items": [
            {
                "item": {
                    "description": "公鸡",
                    "id": 1,
                    "price": "158.00",
                    "product": 1,
                    "stock": 100,
                    "unit": "只"
                },
                "quantity": 2
            },
            {
                "item": {
                    "description": "母鸡",
                    "id": 2,
                    "price": "148.00",
                    "product": 1,
                    "stock": 100,
                    "unit": "只"
                },
                "quantity": 3
            }
        ],
        "order_id": "823a508c-446f-4615-9d6a-1d80c6f1df99",
        "phone": "123456",
        "status": "F"
    }
]
```

- `destination`：订单收货地址；
- `items`：订单包含的项目，其中每个订单项目有两个字段，分别是 `item`（具体的购买项目）和 `quantity`（项目数量）组成；
- `order_id`：订单号，用于后续的订单操作；
- `phone`：订单联系电话；
- `status`：订单状态，其映射关系如下：

```javascript
UNPAID = 'U'       // 未支付
PAID = 'P'         // 已支付
DISPATCHED = 'D'   // 已发货
FINISHED = 'F'     // 已完成
```