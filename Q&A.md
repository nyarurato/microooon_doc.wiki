## トラックボールモジュールからトラックボールが外れた
トラックボールモジュールは接着剤でトラックボールをくっつけているだけなので、再度位置を合わせて接着すれば動作します。
もしく[Blackberry Trackball Breakout](https://www.sparkfun.com/products/retired/9320)のクローン基板を手配して交換してください。

## トラックボールのスピードを変更したい
現状のファームウェアでは変更できないのでソースコードを変更してビルドしてください。
`keyboards/microooon/drivers/sensors/blackberry_trackball.c`がトラックボールの処理について書いてあるファイルです。

https://github.com/nyarurato/microooon_qmk_firmware/blob/microooon/keyboards/microooon/drivers/sensors/blackberry_trackball.c

`DEFAULT_BLACKBERRY_TRACKBALL_CPI 100`となっている部分の数字を書き換えるとスピードが変わると思います。

## トラックボールで右クリックを使えるようにしたい
現状のファームウェアでは変更できないのでソースコードを変更してビルドしてください。
`keyboards/microooon/drivers/sensors/blackberry_trackball.c`がトラックボールの処理について書いてあるファイルです。

https://github.com/nyarurato/microooon_qmk_firmware/blob/microooon/keyboards/microooon/drivers/sensors/blackberry_trackball.c

`pointing_device_driver_get_report`の`mouse_report.buttons =～～`の部分がマウスのボタン情報を入れているところです。
ここに何らかの条件（長押しなど）で右クリックの情報を入れてやれば良いかと思います。

参考：
https://github.com/qmk/qmk_firmware/blob/master/docs/feature_pointing_device.md