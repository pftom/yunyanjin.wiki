## `GET` /cart/entries/

获取购物车内全部条目。

### Example output *(Status 200 OK)*

```json
[
    {
        "id": 1,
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
        "id": 2,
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
]
```

- `id`：购物车条目的 `id`；
- `item`：购买项目；
- `quantity`：购买项目数量。
