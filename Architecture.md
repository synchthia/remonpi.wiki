## How to Work?
![Architecture](https://i.gyazo.com/6d105630e5bea996b9b6e32f9154b8c6.png)
### ハードウェアとの連携
* RemonPiは状態の管理や送信コードの生成のみを行い、ハードウェアの直接的な操作は行われない。
* GPIOを介して、赤外線の発射や温度センサー(未実装)へのアクセスは[HexPi](https://github.com/synchthia/hexpi)にHTTPリクエストを送信して行われる。

## Backend structure
![Structure](https://i.gyazo.com/e8ac29689c84502b2667ec82c751ee84.png)

### server
* エンドポイントの定義。HTTPのAPIなど。

### remote
* 抽象化された各コントローラーのインターフェイスがあり、エンドポイントが叩くことによって適切なcontrollerをリクエストする。

### `<vendor>/<model>`
* 各ベンダ/モデルのコントローラー(送信コードの生成、送信)、状態の管理、テンプレートの管理を行う。