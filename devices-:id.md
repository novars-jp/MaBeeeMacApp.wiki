# /devices/:id

MaBeeeの情報を返します。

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
  - デバイスIDに対応するデバイスが存在しない、もしくは電波がつながりません。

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
- rssi
  - 電波の受信感度
- state
  - disconnected
    - 接続していません。
  - connecting
    - 接続しようとしています。
  - connected
    - 接続しています。
