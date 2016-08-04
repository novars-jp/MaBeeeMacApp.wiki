# /

MaBeeeMacAppの状態のサマリを返します。

## リクエスト

```
http://localhost:11111/
```

## レスポンス

### Status

```
200
```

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

- /scanなどの結果がマージされたレスポンスになります。各要素の詳細については以降にあるそれぞれのAPIを参照してください。
