# /devices

デバイスの一覧を返します。

## リクエスト

```
http://localhost:11111/devices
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
            "name": "MaBeee012345", 
            "pwm_duty": 0, 
            "rssi": -67, 
            "state": "disconnected"
        }, 
        {
            "id": 3, 
            "name": "MaBeee000001", 
            "pwm_duty": 0, 
            "rssi": -73, 
            "state": "disconnected"
        }
    ]
}
```

各パラメータの値については、[/devices/:id](http://github.com/novars-jp/MaBeeeMacApp/wiki/-devices-:id)を参照してください。
