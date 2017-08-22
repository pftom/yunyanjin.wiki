## `GET` /shop/products/{product_id}/

获取单一商品

### Example output *(Status 200 OK)*

```json
{
    "count": 6,
    "next": "http://hostname.com/home/?page=2",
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
        },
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
        },
        ...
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
- `count`: 本次查询结果数据的数量
- `next`: 访问下一页的数据，用于分页
- `previous`: 访问上一页的数据
- `id`： 商品唯一标志
- `name`： 商品名称
- `photo`： 商品图片集
- `description`： 商品描述
- `kind`： 商品规格集
- `price`： 商品规格对应的价格
- `remain`： 商品规格对应库存
- `salesCount`： 商品累计销售量
- `commentsCount`： 商品累计评价量
- `tab`: 代表这个商品属于哪一类
- `detail`: 商品详情
 
  - `product_serial_num`: 生产许可证编号
  - `product_standard_num`: 产品标准号
  - `factory_name`: 厂名
  - `factory_address`: 厂址
  - `phone_num`: 联系电话
  - `expire_date`: 保质期
  - `production_date`: 生产日期
  - `food_additive`: 食品添加剂
  - `net_content`: 净含量
  - `package_manner`: 包装方式
  - `food_kind`: 食品种类
  - `burden_sheet`: 配料表
  - `store_method`: 储藏方法



## `DELETE` /shop/products/{product_id}/

删除单个商品。

### Example output *(Status 204 NO CONTENT)*

表明此商品被删除。

`tab`字段具体含义见 [tab-detail](https://github.com/powerformer/yunyanjin/wiki/shop:-products-list)