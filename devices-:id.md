# /devices/:id

デバイスの情報を返します。

## リクエスト

```
http://localhost:11111/devices/1
```

- :id
  - デバイスのID

## レスポンス

### Status

- 200
  - 正常
- 404
  - デバイスIDに対応するデバイスが存在しません。

### Body

```json
{
    "id": 1, 
    "name": "MaBeee", 
    "pwm_duty": 0, 
    "rssi": -64, 
    "state": "disconnected"
}
```

- id
  - デバイスのID
- name
  - デバイスの名前
- pwm_duty
  - 出力の値 （０〜１００)
  - スキャン中は出力されません
- rssi
  - 電波の受信感度
  - スキャン中のみ出力されます
- state
  - disconnected
    - 接続していません。
  - connecting
    - 接続を開始しています。
    - 一時的に切断しています。
  - connected
    - 接続しています。
