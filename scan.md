# /scan

スキャンの状態を返します。

## リクエスト

```
http://localhost:11111/scan
```

## レスポンス

### Status

- 200

### Body

```json
{
    "scan": true,
}
```

- true
  - スキャン中です。
- false
  - スキャンしていません。
