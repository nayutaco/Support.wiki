# 使い方

* チャネル開設
  * インストール直後はチャネルがないため、送受金が出来ない状態です。そのためまずはチャネル開設を行う必要があります。
  * チャネル開設は以下の2つの方法があります。
    1. on-the-fly
        * Home画面の`Receive(受取)`を押下し、`Amount(金額)`を入力しinvoiceを作成する。その後、作成されたinvoiceに対して別walletにてLightning送金を行う。
        * 送金額は2001 sats以上 200,000 sats以下にすること。その範囲外の値は作成時にエラーになります。
        * on-the-flyの手数料として2000 satsがかかるため、例えば3000 satsでinvoiceを作成してチャネルを開設した場合、開設されたチャネルにて当walletから送金可能となる額は1000 satsになります。(受金可能額は20000 satsとなります。)  
        ![image](https://user-images.githubusercontent.com/27330059/168270575-36c4fa72-1c5f-46ec-8257-91a354a1e773.png)
    1. Submarine Swap
        * Home画面の`Receive(受取)`を押下し、`Receive via Bitcoin address(Bitcoinアドレスで受け取る)`を押下し、Swap用のBitcoinアドレスを作成する。その後、作成されたアドレスに対して、別walletにてBitcoin送金を行う。
        * 送金額は2001 sats以上にすること。これに満たない額での送金ではチャネル開設は行われません。
        * Swapの手数料として2000 satsがかかるため、例えば3000 satsを送金してチャネルを開設した場合、開設されたチャネルにて当walletから送金可能となる額は1000 satsになります。(受金可能額は20000 satsとなります。)  
        ![image](https://user-images.githubusercontent.com/27330059/168271859-d14026bd-fd5b-4bf1-ae80-d6bb1c7aef6b.png)

* Lightningによる送受金
  * 送金
    * Home画面の`Send(送金)`を押下し、invoiceのQRを読み込む、もしくは共有されたinvoiceの文字列を`Paste(貼り付け)`ボタンから読み込むことで送金確認画面が表示されます。
  * 受金
    * Home画面の`Receive(受取)`を押下し、`Amount(金額)`を入力しinvoiceを作成する。表示されたQRを支払いを行うwalletで読み込む、もしくはコピーないし共有ボタンからinvoiceの文字列を支払いを行う相手に共有することで相手が送金を行うことが可能です。