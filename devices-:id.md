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
    "battery_voltage": 0,
    "battery_voltage_updated_at": "2016-08-16T02:49:55.494Z",
    "id": 1,
    "name": "MaBeee002234",
    "pwm_duty": 0,
    "rssi": -74,
    "rssi_updated_at": "2016-08-16T02:52:04.696Z",
    "state": "Disconnected"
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
- rssi_updated_at
  - rssiの更新時間
- battery_voltage
  - 電池電圧
- battery_voltage_updated_at
  - battery_voltageの更新時間
- state
  - Disconnected
    - 接続していません。
  - Connecting
    - 接続を開始しています。
    - 一時的に切断しています。
  - Connected
    - 接続しています。
