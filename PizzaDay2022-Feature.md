# 特徴

* Lightningチャネルの管理が簡単に！
  * Nayuta社が運用する [Lightningサービスプロバイダ(LSP)](https://medium.com/breez-technology/introducing-lightning-service-providers-fe9fb1665d5f)を使うことにより、[ノンカストディアルウォレット](https://coinpost.jp/?post_type=glossary&p=268418)でありながらもチャネルの管理が簡単になりました。
  * [NayutaHub02](https://1ml.com/node/0243fa3ac60cf98f345208be6a0457188fcf69cc04d0abad46b94f9e5ce10e6a39)とチャネルを作成します。
    * `0243fa3ac60cf98f345208be6a0457188fcf69cc04d0abad46b94f9e5ce10e6a39@35.73.133.45:9735`

![image](https://user-images.githubusercontent.com/27330059/168252071-f057d558-7fea-41ff-973e-2b5151dcf9e8.png)

* 即座(on-the-fly)にチャネルを作って使うことができます！
  * 通常のLightningチャネルはオープンを初めてトランザクションが承認されるまで使用することができませんが、今回はすぐに使えるようになります。
    * On-The-Fly Channel Creationと呼んでいます。
    * [bolts](https://github.com/lightning/bolts/pull/910)で仕様検討中です。
  * チャネルが存在しない、あるいは送金できるチャネルがない場合に 2,001 sats 以上を受け取る請求書を作成して Lightning受金した場合、LSP が手数料として 2,000 sats を差し引いた額でチャネルを作ります
    * 送金が成功しない場合は手数料を受け取りません。

![image](https://user-images.githubusercontent.com/27330059/168958275-d4d0c12e-b083-4157-b9cb-6c8374def11c.png)
![image](https://user-images.githubusercontent.com/27330059/168266081-808bf84d-6111-4bed-a11e-30b8ca599b98.png)

* Bitcoinを使ってLightningチャネルを作ることができます！
  * On-The-Fly Channel Creation は Lightning受金によってチャネルを作りますが、Bitcoinを送金することでチャネルを作ることもできます。
    * Submarine Swapと呼んでいます。
  * ウォレットアプリが Lightning受金しないと LSP が Bitcoinを受け取ることができない特殊な Bitcoinアドレスを作り、そこに送金したトランザクションが承認されるとチャネルの作成および Lightning受金が行われます。
  * 2,001 sats 以上の送金を行うと、LSP が手数料として 2,000 sats を差し引いた額でチャネルを作ります。
    * 送金が成功しない場合は手数料を受け取らず、一定期間後にPizzaアプリから払い戻せるようになります。

![image](https://user-images.githubusercontent.com/27330059/168959505-9605a2b7-bcfe-4a65-86a7-f50e77bd33d8.png)
![image](https://user-images.githubusercontent.com/27330059/168267446-3b7c73df-4bb9-4c48-83e8-dfe97b5186ac.png)
