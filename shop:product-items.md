## `GET` /shop/products/{product_id}/items/

获取商品全部购买项目。

```json
[
    {
        "description": "母鸡",
        "id": 2,
        "price": "148.00",
        "product": 1,
        "stock": 100,
        "unit": "只"
    },
    {
        "description": "公鸡",
        "id": 1,
        "price": "158.00",
        "product": 1,
        "stock": 100,
        "unit": "只"
    }
]
```

每个 `item` 的字段含义如下：

- `id`：购买项目的 `id`；
- `description`：项目描述；
- `price`：价格；
- `product`：产品序号；
- `stock`：库存；
- `unit`：产品单位。