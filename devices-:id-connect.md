# /devices/:id/connect

デバイスに接続します。

## リクエスト

```
http://localhost:11111/devices/1/connect
```

- :id
  - デバイスのIDを指定します

## レスポンス

### Status

- 200

- 404
  - デバイスが見つかりません

### Body

- なし