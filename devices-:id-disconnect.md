# /devices/:id/disconnect

デバイスの接続を解除します。

## リクエスト

```
http://localhost:11111/devices/1/disconnect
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