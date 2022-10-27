Nayuta Wallet create keys in app database.  
You must have your own backup of your wallet.  
If you lose access to your wallet without a backup, there is no way to get your balance back.

## Backup

### Passphrase

The most important data.  
Be sure to back up your data as it contains not only Bitcoin but also Lightning data.

It is displayed when the wallet is created for the first time, but can also be viewed from the menu.

![image](https://user-images.githubusercontent.com/27330059/198260326-262bd57f-5342-4d2d-8ba0-a6ceec596e1c.png)

### Channel backup

Lightning Channel backups are linked to a passphrase.

* You cannot use Lightning Channel backup data from a wallet with a different passphrase.
* Restoring from a Lightning Channel Backup will restore the channel balance in Bitcoin, but will close the Lightning Channel.

[LND technical document](https://github.com/lightningnetwork/lnd/blob/master/docs/recovery.md#off-chain-recovery)

#### Backup to Google Drive

When backup to Google Drive is enabled, the backup is automatically made to the application folder in the user's Google account.

![image](https://user-images.githubusercontent.com/27330059/198259498-582f75dd-bf57-4db7-9038-22608e4ba80e.png)

![image](https://user-images.githubusercontent.com/27330059/198257874-07668156-81d3-47e4-9340-6fff58e24124.png)

