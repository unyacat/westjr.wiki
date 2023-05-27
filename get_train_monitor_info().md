# get_train_monitor_info() -> TrainMonitorInfo
列車内の情報・状態(混雑度や室温、設備など)を取得できます。
走行位置とは異なります。

## 内容
https://www.train-guide.westjr.co.jp/api/v3/trainmonitorinfo.json

情報を得るためには列車番号が必要になるため、基本的には走行位置を取得したのち、列車番号を取得してから利用します。

## 使い方
### 引数
なし
### 戻り値
* `TrainMonitorInfo`: 
  - update: str = 更新時刻
  - trains: Dict[str, List[Cars]] ((列車番号: Cars})
     - Cars: List[Cars]
        - Car: 
          - carNo: int = 車両番号
          - status: int = ?
          - congestion: int = 混雑度
          - temp: int = 気温
          - facilities: List[int]
          - types: List[int]


## 例
```
tr_info = jr.get_train_monitor_info().trains["1151C"]
print(tr_info)
# >> [Cars(cars=[Car(carNo=1, status=1, congestion=21, temp=25, facilities=[1, 2], types=[]), Car(carNo=2, status=1, congestion=15, temp=25, facilities=[], types=[3]), Car(carNo=3, status=1, congestion=19, temp=25, facilities=[], types=[]), Car(carNo=4, status=1, congestion=9, temp=25, facilities=[], types=[]), Car(carNo=5, status=1, congestion=18, temp=25, facilities=[], types=[4]), Car(carNo=6, status=1, congestion=14, temp=25, facilities=[], types=[3]), Car(carNo=7, status=1, congestion=12, temp=24, facilities=[], types=[])])]

```
