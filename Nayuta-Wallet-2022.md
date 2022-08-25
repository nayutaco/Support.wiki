Nayuta Wallet is the Lightning wallet.

## Menu

* Feature
* [Release Note](https://github.com/nayutaco/Support/wiki/Nayuta-Wallet-2022-Release-Note)
* [Limitation](https://github.com/nayutaco/Support/wiki/Nayuta-Wallet-2022-Limitation)
* [Channel Open](https://github.com/nayutaco/Support/wiki/Nayuta-Wallet-2022-Channel-Open)
* [Usage](https://github.com/nayutaco/Support/wiki/Nayuta-Wallet-2022-Channel-Open-usage)
* [Backup/Restore](https://github.com/nayutaco/Support/wiki/Nayuta-Wallet-2022-Backup-Restore)

## Feature

### Easy Lightning channel management

The system uses a [Lightning Service Provider(LSP)](https://medium.com/breez-technology/introducing-lightning-service-providers-fe9fb1665d5f), which facilitates channel management of the wallet.  
You can open a channel by transferring Lightning or Bitcoin from another wallet, including fees.

![image](https://user-images.githubusercontent.com/27330059/182097250-16da6a9f-6596-47e5-8ac6-48b7186b4357.png)

### Non-custodial wallet

Nayuta Wallet is a non-custodial wallet.  
You can get your Bitcoin balance back by saving your passphrase and channel backup file.

![image](https://user-images.githubusercontent.com/27330059/182121837-773fa704-af24-48c7-bb44-21936a1992fb.png)

⚠ Since the LN specification requires that the Lightning node periodically monitor the Blockchain to keep the channel secure, this app should also be periodically activated(4,032 blocks ≒ 28 days. Recommend earlier). You can also register Watchtower in the settings to monitor it externally.  

[> Details](https://github.com/nayutaco/Support/wiki/Nayuta-Wallet-2022-Safety)