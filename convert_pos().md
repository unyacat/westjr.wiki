# convert_pos()

## 使い方
### 引数
* train: 列車走行位置の列車データ   

`westjr.WestJR().convert_pos(train=tr)`

## Example
```
train = jr.get_trains(line="kobesanyo").trains
tr = train[0]
prev, next = jr.convert_pos(train=tr, line="kobesanyo")
print(prev)
# 例: 新大阪
```

