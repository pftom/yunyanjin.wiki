## `POST` /shop/products/{product_id}/new

新增商品

### Example input

```json
{
    "name": "乌骨鸡",
    "photo": [ null, null, null ],
    "description": "没有最丑，只有更丑",
    "detail": {
       "product_serial_num": "QS1505 0401 6545",
       "product_standard_num": "DB15/432",
       "factory_name": "内蒙古科尔沁牛业股份有限公司肉制品分公司",
       "factory_address": "常德国常德省常德市常德",
       "phone_num": "0475-8251032",
       "expire_date": 270,
       "production_date": "2017-08-22",
       "food_additive": "乙基麦芽酸，食用香精",
       "net_content": 250,
       "package_manner": "包装食品条形码: 6932903270973",
       "food_kind": "肉类",
       "burden_sheet": "鲜猪肉，鸡肉",
       "store_method": "避免阳光直射，阴凉..."
    },
    "kind": [ 300, 200, 100 ],
    "price": [ 6, 66, 666 ],
    "remain": [ 6, 66, 666 ],
    "specification": "克",
    "tab": "nature-material"
}
```


### Example output *(Status 201 CREATED)*

```json
{
    "count": 66,
    "next": "http://hostname.com/home/?tab=nature-material&page=2",
    "previous": null,
    "results": [
        {
            "id": 1,
            "name": "乌骨鸡",
            "photo": [ null, null, null ],
            "description": "没有最丑，只有更丑",
            "detail": {
               "product_serial_num": "QS1505 0401 6545",
               "product_standard_num": "DB15/432",
               "factory_name": "内蒙古科尔沁牛业股份有限公司肉制品分公司",
               "factory_address": "常德国常德省常德市常德",
               "phone_num": "0475-8251032",
               "expire_date": 270,
               "production_date": "2017-08-22",
               "food_additive": "乙基麦芽酸，食用香精",
               "net_content": 250,
               "package_manner": "包装食品条形码: 6932903270973",
               "food_kind": "肉类",
               "burden_sheet": "鲜猪肉，鸡肉",
               "store_method": "避免阳光直射，阴凉..."
            },
            "kind": [ 300, 200, 100 ],
            "price": [ 6, 66, 666 ],
            "remain": [ 6, 66, 666 ],
            "specification": "克",
            "salesCount": 666,
            "commentsCount": 2333,
            "tab": "nature-material"
        }
    ]
}
```

各字段具体含义 [product-detail](https://github.com/powerformer/yunyanjin/wiki/shop-detail)

`tab`字段具体含义见 [tab-detail](https://github.com/powerformer/yunyanjin/wiki/shop:-products-list)
