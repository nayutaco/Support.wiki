Nayuta Wallet creates keys in the app database.  
You must have your own backup of your wallet.  
If you lose access to your wallet without a backup, there is no way to get your balance back.

## Backup

### Passphrase

The most important data.  
Please be sure to back up your data because it contains not only Bitcoin but also Lightning data.  
**※ Please back up your passphrase!**

It is displayed when the wallet is created for the first time, but can also be viewed from the menu.

![image](https://user-images.githubusercontent.com/27330059/198260326-262bd57f-5342-4d2d-8ba0-a6ceec596e1c.png)

### Channel backup

Lightning Channel backups are linked to a passphrase.

* You cannot use Lightning Channel backup data from a wallet with a different passphrase.
* Restoring from a Lightning Channel Backup will restore the channel balance in Bitcoin, but will close the Lightning Channel.

[LND technical document](https://github.com/lightningnetwork/lnd/blob/master/docs/recovery.md#off-chain-recovery)

#### Auto Backup

##### Google Drive (Android)

When backup to Google Drive is enabled, the backup is automatically made to the application folder in the user's Google account.  
For the first time, you must give permission to access Google Drive.

![image](https://user-images.githubusercontent.com/27330059/198261064-9757e0e8-efc7-401d-9834-b5c4810eca9d.png)

### Manual Backup / Recovery

You can backup to local storage manually.  

![image](https://github.com/nayutaco/Support/assets/27330059/8eeb5eba-b6a8-4e9b-a2ff-37c4a70f491c)

#### Backup

Tap Manual Backup to specify the folder where the files will be stored.

* application.backup
* channel.backup

※NOTE: Please back up your passphrase! These files are used after wallet restoration by the passphrase.

#### Recovery

The wallet must be restored by the passphrase.  
After restoring the wallet, place "Manual: Channel balance recovery" and "Manual: App data recovery and restart".  

* If the passphrase and "channel.backup" do not match, the process fails.

