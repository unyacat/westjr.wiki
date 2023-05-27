# get_maintenance(area: str) -> AreaMaintenance
事前に告知されている運行状況を返します。

## 内容
メンテナンス予定を取得して返します。大雪などで運休が予定されているときのみ情報が載ります。  
参考: https://github.com/unyacat/westjr/pull/35

## 使い方
### 引数
* [必須] `area`: str = エリア名
### 戻り値
* `AreaMaintenance`
  - status: int = 情報なし(0) か 情報あり(1)
  - notification: Notification
     - groupId: int = 告知情報ごとのID?更新されるとIDが変わる?
     - text: str = 告知情報
     - duration: str = (不明)
  - maintenance: Maintenance
     - title: str
     - text: str
     - duration: str
     - linkTitle: str
     - linkUrl: str

## 例
```
jr = jr = westjr.WestJR()
maintenance = jr.get_maintenance(area="kinki")
```

