# MongoDB的备忘


+ 查询某个array不为空的结果

```json
{
  "adData.crawlTime": { $not: {$size: 0} }
}
```
