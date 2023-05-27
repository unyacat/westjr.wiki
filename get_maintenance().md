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

## 例
```
jr = jr = westjr.WestJR()
maintenance = jr.get_maintenance(area="kinki")
```

