## `GET` /

获取首页部分商品数据

```json
{
    "count": 66,
    "next": "http://hostname.com/home/?page=2",
    "previous": null,
    "results": [
        {
            "id": 1,
            "name": "乌骨鸡",
            "photo": [ null, null, null ],
            "description": "没有最丑，只有更丑",
            "kind": [ 300, 200, 100 ],
            "price": [ 6, 66, 666 ],
            "remain": [ 6, 66, 666 ],
            "salesCount": 666,
            "commentsCount": 2333
        },
        {
            "id": 1,
            "name": "乌骨鸡",
            "photo": [ null, null, null ],
            "description": "没有最丑，只有更丑",
            "kind": [ 300, 200, 100 ],
            "price": [ 6, 66, 666 ],
            "remain": [ 6, 66, 666 ],
            "salesCount": 666,
            "commentsCount": 2333
        },
        ...
        {
            "id": 1,
            "name": "乌骨鸡",
            "photo": [ null, null, null ],
            "description": "没有最丑，只有更丑",
            "kind": [ 300, 200, 100 ],
            "price": [ 6, 66, 666 ],
            "remain": [ 6, 66, 666 ],
            "salesCount": 666,
            "commentsCount": 2333
        }
    ]
}
```

- `id`： 商品唯一标志
- `name`： 商品名称
- `photo`： 商品图片集
- `description`： 商品描述
- `kind`： 商品规格集
- `price`： 商品规格对应的价格
- `remain`： 商品规格对应库存
- `salesCount`： 商品累计销售量
- `commentsCount`： 商品累计评价量
