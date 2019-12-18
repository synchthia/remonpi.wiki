## Backend structure
![Structure](https://i.gyazo.com/e8ac29689c84502b2667ec82c751ee84.png)

### server
* エンドポイントの定義。HTTPのAPIなど。

### remote
* 抽象化された各コントローラーのインターフェイスがあり、エンドポイントが叩くことによって適切なcontrollerをリクエストする。

### <vendor>/<model>
* 各ベンダ/モデルのコントローラー(制御,)