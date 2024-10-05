# Release Note (Android)

## v0.7.2

* Nayuta Wallet is sunsetting.
* If your wallet balance is 0 sats, the channels will be automatically closed.
* Fixed shutdown from notification bar(v0.7.1)
* Fixed Fixed debug log file export(v0.7.2)

## v0.7.1

* Nayuta Wallet is sunsetting.
* If your wallet balance is 0 sats, the channels will be automatically closed.
* Fixed shutdown from notification bar(v0.7.1)

## v0.7.0

* Nayuta Wallet is sunsetting.
* If your wallet balance is 0 sats, the channels will be automatically closed.

## v0.6.0

* Remove "Receive via Bitcoin address" menu

<details>
<summary>Older releases</summary>
## v0.5.0

* Update LND
* Tutorials can now be viewed from the Settings screen


## v0.4.0

* Update Internal libraries

## v0.3.0

* Increased the wallet limit to 2,000,000 sats
* The limit on the amount that can be deposited in a single transaction has been removed

## v0.2.1

* Fix the bug about scanning LNURL Pay QR code

## v0.2.0

* Support for LNURL Pay QR code payments

## v0.1.10

* Fix the bug in a certain case LNURL withdraw fails.
* Fix the bug at max fee rate setting modal.

## v0.1.9

* Lapps: Add "[Coin Climber](https://play.google.com/store/apps/details?id=com.nayuta.coinclimber)"

## v0.1.8

* Application icon updated.
* Lapps: [THNDR](https://www.thndr.games/) games added

## v0.1.7

* SEND: Support no amount invoice sending
  - ![image](https://user-images.githubusercontent.com/27330059/232950552-9aa7859c-a5e1-4db8-9749-754278cddaea.png)
  - The same applies to invoice intent from another app ([sample movie](https://user-images.githubusercontent.com/27330059/232957038-9de7e329-76a8-4b83-820f-e41e02026258.mp4))
* SEND: Do not display the route creation dialog by LSP
* Bug fixes

## v0.1.6

* Support lightning invoice intent(e.g. Amethyst)
  * format: `lightning:lnbc....`
* Bug fixes

## v0.1.5

* Bug fix
  * Invoice creation sometimes fails due to lack of route_hints.
  * Fix re-creating payment relay route API
    * [Blog: Introduction of Nayuta Wallet (December 2022) — Part 2](https://medium.com/nayuta-en/introduction-of-nayuta-wallet-december-2022-part-2-8bc2cea22ca2)
    * There were cases where route creation failed during the process.
* After re-creating payment relay route, send the failed information to the server if the transfer ultimately fails
  - ![image](https://user-images.githubusercontent.com/27330059/217190249-8dfa8292-67e6-47f5-b0cd-dadb3bc58559.png)
  - [detail](https://github.com/nayutaco/Support/wiki/Nayuta-Wallet-2022-Payment-Receive#create-payment-route-by-lsp)

## v0.1.4

* Small improvements

## v0.1.3

* Add menu: "Lapps"
  * Apps that will be supported are [Lightning Crush](https://play.google.com/store/apps/details?id=com.hanseikai.LightningCrush) and [SaruTobi](https://play.google.com/store/apps/details?id=com.mandelduck.sarutobilightning).
  * Both apps will be supported from versions updated after November 2022.
* Change history export format to CSV
* Some fix
  * Fail transfer for on-the-fly channel creation invoice

## v0.1.2

* Check for updates from Google Play when launching the application

## v0.1.1

* update LND: v0.15.4-beta

## v0.1.0

* First release

### v0.1.0-rc3(closed test)

* Security: Prohibit screenshot setting
* Backup: Enable backup to Google Drive
* Home: Display sendable/receivable amount
* Detail Settings: Close all channels
* Detail Settings: [Rescan wallet](https://github.com/lightningnetwork/lnd/blob/master/docs/recovery.md#forced-in-place-rescan)
* Watch channel closing after LND stopped

### v0.1.0-rc2(closed test)

* update [LND v0.15.2-beta](https://github.com/lightningnetwork/lnd/blob/master/docs/release-notes/release-notes-0.15.2.md)

### v0.1.0-rc1(closed test)

* Begin closed test

</details>
