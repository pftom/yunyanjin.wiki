## `GET` /shop/

获取全部商品列表

### Query parameters

`tab`: 不同种类的选项栏，选项如下：

- `nature-material`: 天然食材
- `artifical-food`: 加工食品
- `drink`: 饮品
- `handicraft`: 手工艺品

例如：

- `/shop/?tab=nature-material` 查询选项栏为`nature-material`的所有商品

### Example output *(Status 200 OK)*

```json
{
    "count": 66,
    "next": "http://hostname.com/qa/?page=2",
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
            "commentsCount": 2333,
            "tab": "artifical-food"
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
            "commentsCount": 2333,
            "tab": "artifical-food"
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
            "commentsCount": 2333,
            "tab": "artifical-food"
        }
    ]
}
```