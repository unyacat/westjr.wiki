# get_trains()

## Example
`westjr.WestJR(line="kobesanyo", area="kinki").get_trains()`  
-> [https://www.train-guide.westjr.co.jp/api/v3/kobesanyo.json](https://www.train-guide.westjr.co.jp/api/v3/kobesanyo.json)  
line に入れることができる値は const.lines にあります．

## 取れる値
### update
情報更新日時．取得日時ではない．
### trains[]
```
    {
      "no": "1186C",         # 列車番号
      "pos": "0414_0415",    # 走行区間．_以後が####の場合停車をしめす．jr.convert_pos()で駅名に置換可能．
      "direction": 0,        # 上り(0)か下り(1)か
      "nickname": "",        # 特急名等列車の別名 ex.スーパーはくと１０号
      "type": "10",          # 列車種別に対応．
      "displayType": "普通",  # 列車種別
      "dest": {
        "text": "高槻",       # 行き先
        "code": "0408",      # 行き先
        "line": "hokuriku"
      },
      "via": "",             # 経由． ex.琵琶湖線
      "delayMinutes": 0,     # 遅延時分
      "typeChange": "",      # 区間によって列車種別が変わる場合．ex.西明石－高槻間快速
      "numberOfCars": 7      # 車両数
    },
```