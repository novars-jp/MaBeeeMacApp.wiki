# /

MaBeeeMacAppの状態のサマリを返します。

## リクエスト

```
http://localhost:11111/
```

## レスポンス

### Status

- 200

### Body

```json
{
    "devices": [
        {
            "id": 1,
            "name": "MaBeee002234",
            "pwm_duty": 0,
            "rssi": -74,
            "state": "disconnected"
        }
    ],
    "scan": true,
    "state": "PoweredOn"
}
```

- 各パラメータの詳細はリンク先を参照してください。
  - [state](https://github.com/novars-jp/MaBeeeMacApp/wiki/-state)
 　　- [scan](https://github.com/novars-jp/MaBeeeMacApp/wiki/-scan)
  - [devices](https://github.com/novars-jp/MaBeeeMacApp/wiki/-devices)
 
