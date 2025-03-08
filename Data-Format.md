## 基本フォーマット

### リクエスト

```json
{
  "id": "<string>",
  "cmd": "<string>",
  "params": {}
}
```

(`params`はoptional)

|cmd|Description|
|---|:---|
|BEGIN_BSMD|BSMDの自動送信を開始|
|BEGIN_PANEL|Panelの自動送信を開始|
|BEGIN_SOUND|Soundの自動送信を開始|
|BEGIN_TRVIS|TRViS用のデータ自動送信を開始|
|END_BSMD|BSMDの自動送信を終了|
|END_PANEL|(略)|
|END_SOUND|(略)|
|END_TRVIS|(略)|
|WATCH|指定のフィールドの購読を開始|
|UNWATCH|指定のフィールドの購読を解除|

### レスポンス

```json
{
  "id": "<string>",
  "success": true,
  "params": {
    "msg": "<string>"
  }
}
```

(`params`はoptional)

## データ転送

### BIDS Shared Memory Data

|Header|Content|
|---|:---|
|`trWB`|BIDS Shared Memory Data|
|`trWP`|BIDS Panel Data Array|
|`trWS`|BIDS Sound Data Array|
|`trVS`|TRViS State Data|
|`trVT`|TRViS Timetable Data|
