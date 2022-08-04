# How to start

The Lightning Wallet requires a Lightning Channels. 
  
There are two ways to open channel.  
Either method will cost 2,000 sats in fees. For example, if you request 5,000 sats when there are no channels, your balance will be 3,000 sats after the channels are created.

![image](https://user-images.githubusercontent.com/27330059/182124464-ddedbf68-d5d3-44cf-86d0-06cb4817526b.png)

## via Lightning (on-the-fly channel creation)

If you want to receive Lightning with no channels or insufficient capacity, create a invoice to create channels.  
(Since the invoice includes fees, 2,001 sats is required.)

![image](https://user-images.githubusercontent.com/27330059/182126912-e6a44513-f274-4fdf-9a5b-d14a382be3f4.png)

## via Bitcoin (submarine swap)

Similarly, you can also create a channel by receiving Bitcoin.  
Because of the transfer to the script using [HTLC](https://en.bitcoin.it/wiki/Hash_Time_Locked_Contracts), the LSP cannot receive Bitcoin until the channel creation is successful and Nayuta Wallet receives Lightning.

![image](https://user-images.githubusercontent.com/27330059/182127446-77558768-212a-44f8-a291-fa0fa508e58b.png)

## Example

Here is an example of creating a channel with a local balance of 3,000 sats.

### Example 1 : You have another Lightning wallet

If you have a separate Lightning wallet, making a Lignting invoice in Nayuta Wallet and transferring from that wallet would result in smaller fees.

![image](https://user-images.githubusercontent.com/27330059/182763607-3397dad7-a2de-4828-a485-aa5591a029b1.png)

### Example 2 : You have a Bitcoin wallet

You can also make Lightning channel by Bitcoin transfer.  
However, it takes longer for Bitcoin transactions to be confirmed, and the fees are generally higher than for Lightning transfers.

![image](https://user-images.githubusercontent.com/27330059/182764426-4c9f6710-bbb2-4467-9ee2-5da2af814b84.png)

