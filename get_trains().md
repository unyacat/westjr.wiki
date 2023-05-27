# get_trains()(line: str) -> TrainPos
路線名を引数に列車走行位置の列車情報を返します。

## 内容
`TrainPos`は`update`と`TrainsItem[]`から成ります。
* `update`
更新された時間です。
* `TrainsItem`
  - `no`: str = 列車番号
  - `pos`: str = 走行区間．_以後が####の場合停車をしめす．jr.convert_pos()で駅名に置換可能．
  - `direction`: int = 上り(0)か下り(1)か
  - `nickname`: str = 特急名等列車の別名 ex.スーパーはくと１０号
  - `type`: str = 列車種別
  - `displayType`: str = 列車種別
  - `dest`: Dest
    - `text`: str = 行き先
    - `code`: str = 行き先
    - `line`: str = 路線名
  - `via`: str = 経由． ex.琵琶湖線
  - `delayMinutes`: int = 遅延時分
  - `typeChange`: str = 区間によって列車種別が変わる場合の表記 ．ex.西明石－高槻間快速
  - `numberOfCars`: int = 車両数

## 使い方
### 引数
* [必須] `line`: str = 路線名
### 戻り値
* TrainPos

## 例
```
jr = westjr.WestJR()
trains = jr.get_trains(line="kobesanyo")
```

