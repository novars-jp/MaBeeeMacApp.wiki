# /devices/:id/update

デバイスのプロパティの更新を指示します。

## リクエスト

```
http://localhost:11111/devices/1/update?p=rssi
```

- :id
  - デバイスのID

- p
  - 更新するプロパティを指定します。現在は以下のいずれかの値が指定可能です。
    - rssi
    - battery_voltage

## レスポンス

### Status

- 200
  - 正常
- 404
  - デバイスIDに対応するデバイスが存在しません。
- 400
  - デバイスに接続していません。先に/devices/:id/connectを実行してください。
  - スキャン実行中は属性を設定できません。先に/scan/stopでスキャンを停止してください。
  - プロパティに指定した値が不正です。

### Body

- なし