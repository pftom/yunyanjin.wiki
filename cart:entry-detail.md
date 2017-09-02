## `PUT` /cart/entries/{entry_id}/

更新购物车单个条目。

### Example input

```json
{
  "quantity": 3
}
```

- `quantity`：修改后的项目数量。

### Example output *(Status 200 OK)*

```json
{
  "quantity": 3
}
```

## `DELETE` /cart/entries/{entry_id}/

删除购物车单个条目。

### Example output *(Status 204 NO CONTENT)*

这表明已成功删除。