# /devices/:id

##　リクエスト

```
http://localhost:11111/devices/1
```

- :id
  - デバイスのID

## レスポンス

### Status

- 200

- 404
  - デバイスIDに対応するデバイスが存在しない、もしくは電波がつながりません。


- id
- name
- pwm_duty
- rssi
- state