# FAQ

## アプリ本体について

### アプリに不具合、あるいは分からないことがあった場合はどうするとよいですか？

Nayutaサポート support@nayuta.co まで email を送って下さい(アプリの Supportメニューからでもよいです)。  
アプリを申請したときのメールアドレスが望ましいです。  
ノンカストディアルウォレットのため送金の差し戻しなどはできませんが、できるかぎり対応いたします。

### このアプリはいつまで使えますか？

2022年6月15日くらいまでにする予定です。

### アプリの期限後はどうしたらよいですか？

所持されている残高を別の Lightningウォレットに送金してください。

### なぜアプリをインストールするのに申請がいるのですか？

今回は Google Play の[内部テスト](https://support.google.com/googleplay/android-developer/answer/9845334?hl=ja)という分類でアプリをアップしており、内部アプリを利用するには Google Play にインストールする Android端末のメールアドレスを登録する必要があるためです。  
またバックアップファイルを Googleドライブに保存するために Google Drive API を使用しており、これもテスト版を使っているためメールアドレスを登録します。  
アプリの期限後にメンテナンスが不要となった時点で登録を削除する予定です。

### アプリ名が「NC2 PizzaDay 2022」でしたが「NC2」はなんでしょうか？

アプリの開発コードネームです。

## アプリの設定について

### 言語設定の切り替えはどのように行いますか？

Home画面左上の`≡`ボタンを押下し、`Detail Settings(詳細設定)` → `Language(言語設定)`の順で設定。

## LSPについて

### LSPとはなんですか？

Lightning Service Providerの略で、インターネットに対するISP(Internet Service Provider)のような役割になります。

### LSPはどのようなことができますか？

今回のPizzaアプリでは以下の機能を提供します。

* Lightning送金によってチャネルをオープンする on-the-fly channel creation機能
* BTC送金によってチャネルをオープンする Submarine Swap機能

### LSPを使うことでLightningネットワークでの送金をBitcoin送金に変換することはできますか？

できません。

## Submarine Swapについて

### Submarine Swapとは何ですか？

当wallet では、Bitcoinと引き換えに Lightning Networkのチャネルを開設して Lightning Networkで使用できる残高を得ることを指します。

### どのようにして Bitcoinを送金するのですか？

Lightning Networkの受け取りボタンをタップすると Bitcoin で受け取るボタンが表示されるのでタップして下さい。  
そうすると Bitcoinアドレスが表示されるので、そのアドレスに対して 2,001 sats～ 200,000 sats の範囲で Bitcoinを送金して下さい。  
送金したトランザクションがブロックチェーン上で承認されたとアプリが判断すると Submarine Swap が開始されて手数料を引いた額を受け取ります。

### Swap というからには「交換」なのですか？

はい。ただ Bitcoin と Lightning の交換ではなく、当wallet が最終的に Lightning を受け取る請求書と、受け取った証明書(のようなもの)を交換に使っています。  
  
まず、Swap にしようする Bitcoin アドレスは通常のアドレスではなく、処理をしないと受け取ることができないスクリプト形式になっています。  
そのアドレスに送金された Bitcoinを使いたい場合、以下のどちらかの処理が必要になります。

* 当wallet が発行した請求書に対する受け取り証明書(preimageといいます)を使って LSPが署名を行う
* 一定期間経過後、当wallet が署名を行う

正常に Swap するのは 1番目のパターンで、当wallet が Lightning を受け取って証明書を受け取ると、それによって LSP が Bitcoin を受け取る処理を行います。  
もし何らかの理由で LSP が Swap の処理をしなかった場合は、当wallet が一定期間後に自分で Bitcoinを受けとる処理を行います(払い戻しが発生するのはこのパターンです)。