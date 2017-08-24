## `GET` /shop/products/{product_id}/

获取单一商品。

### Example output *(Status 200 OK)*

```json
{
    "description": "商品简介",
    "image": "http://localhost:8000/media/products/%E4%B9%8C%E9%AA%A8%E9%B8%A1.jpg",
    "info": "商品详情",
    "items": [
        2,
        1
    ],
    "name": "商品名字"
}
```