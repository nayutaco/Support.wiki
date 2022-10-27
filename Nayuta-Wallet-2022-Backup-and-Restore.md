Nayuta Wallet create keys in app database.  
You must have your own backup of your wallet.  
If you lose access to your wallet without a backup, there is no way to get your balance back.

## Backup

### Passphrase

The most important data.  
Be sure to back up your data as it contains not only Bitcoin but also Lightning data.

It is displayed when the wallet is created for the first time, but can also be viewed from the menu.

![image](https://user-images.githubusercontent.com/27330059/182774255-4f94a2ef-3480-49ec-8839-58274230cdd8.png)

### Channel backup

Lightning Channel backups are linked to a passphrase.

* You cannot use Lightning Channel backup data from a wallet with a different passphrase.
* Restoring from a Lightning Channel Backup will restore the channel balance in Bitcoin, but will close the Lightning Channel.

[LND technical document](https://github.com/lightningnetwork/lnd/blob/master/docs/recovery.md#off-chain-recovery)
