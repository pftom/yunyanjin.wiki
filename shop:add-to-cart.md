## `GET` /shop/add-to-cart

添加购买项目到购物车。

### Example input

```json
{
  "item": 1,
  "quantity": 2
}
```

- `item`：商品购买项目的 `id`；
- `quantity`：项目的数目。

### Example output *(Status 201 CREATED)*