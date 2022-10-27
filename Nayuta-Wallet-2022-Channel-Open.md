# How to start

The Lightning Wallet requires a Lightning Channels. 
  
There are two ways to open channel.  
Either method will cost 2,000 sats in fees. For example, if you request 5,000 sats when there are no channels, your balance will be 3,000 sats after the channels are created.

![image](https://user-images.githubusercontent.com/27330059/182124464-ddedbf68-d5d3-44cf-86d0-06cb4817526b.png)

## via Lightning (on-the-fly channel creation)

If you want to receive Lightning with no channels or insufficient capacity, create a invoice to create channels.  
(Since the invoice includes fees, 2,001 sats is required.)

![image](https://user-images.githubusercontent.com/27330059/182126912-e6a44513-f274-4fdf-9a5b-d14a382be3f4.png)

### example

![image](https://user-images.githubusercontent.com/27330059/198171726-1cbc97de-8cfa-4223-a3f7-4d1da487bf12.png)

## via Bitcoin (submarine swap)

Similarly, you can also create a channel by receiving Bitcoin.  
Because of the transfer to the script using [HTLC](https://en.bitcoin.it/wiki/Hash_Time_Locked_Contracts), the LSP cannot receive Bitcoin until the channel creation is successful and Nayuta Wallet receives Lightning.

![image](https://user-images.githubusercontent.com/27330059/182127446-77558768-212a-44f8-a291-fa0fa508e58b.png)

### example

![image](https://user-images.githubusercontent.com/27330059/198171789-4d776c5c-f110-485b-a0f2-9f8637970628.png)
