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

For the first time, you will need to give permission to access Google Drive.

![image](https://user-images.githubusercontent.com/27330059/198261064-9757e0e8-efc7-401d-9834-b5c4810eca9d.png)


