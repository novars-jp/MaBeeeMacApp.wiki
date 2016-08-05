# /devices/:id/set

デバイスの属性を設定します。現在のところpwm_dutyのみ対応しています。

## リクエスト

```
http://localhost:11111/devices/1/set?pwm_duty=100
```

- :id
  - デバイスのIDを指定します。

- ?pwm_duty=100
  - MaBeeeの出力を0〜１００で指定します。


## レスポンス

### Status

- 200

- 404
  - デバイスがみつかりません

- 400
  - デバイスに接続していません。先に/devices/:id/connectを実行してください。
  - スキャン実行中は属性を設定できません。先に/scan/stopでスキャンを停止してください。

### Body

- なし