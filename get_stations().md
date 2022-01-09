# get_stations()

## Example
`westjr.WestJR(line="kobesanyo", area="kinki").get_stations()`
-> [https://www.train-guide.westjr.co.jp/api/v3/kobesanyo_st.json](https://www.train-guide.westjr.co.jp/api/v3/kobesanyo_st.json)

## 取れる値
### stations[]
```
    {
      "info": {
        "name": "明石",        # 駅名
        "code": "0441",       # 駅番号．走行位置で利用する．const.stに対応表がある．
        "stopTrains": [       # 停車列車種別．const.stopTrainsに対応表がある．
          1,
          2,
          5
        ],
        "typeNotice": null,   # ex.一部普通は通過
        "transfer": [         # 乗換案内．他社線も含む．以下Webページレンダリング用．
          {
            "name": "山陽電鉄",
            "type": 4,
            "code": "sanyorailway",
            "link": null,
            "linkCode": null
          }
        ],
        "line": null,
        "pairDisplay": null,
        "lines": null
      },
      "design": {
        "mark": null,
        "upside": null,
        "downside": null
      }
    }
```