# convert_stopTrains(stopTrains: List[int]) -> List[str]


## 内容
駅情報に含まれる停車する種別を示す`stopTrains`の値を文字列に変換します。

## 使い方
### 引数
* [必須] `stopTrains`: 駅情報に含まれる`stopTrains`の値
### 戻り値
* 種別



## 例
```
station = jr.get_stations(line="kyoto").stations[0]
print(jr.convert_stopTrains(station.info.stopTrains))
# >> (例)['新快速', '快速', '特急']

```

