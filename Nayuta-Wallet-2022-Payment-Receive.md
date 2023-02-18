# Payment and Receive on Lightning Network

## Payment

Nayuta Wallet can transfer with Lightning Network.

* Scan the invoice QR code with a camera
* Paste the invoice string from clipboard

![image](https://user-images.githubusercontent.com/27330059/217146459-f5c51515-535f-4394-b23a-8ae1aae00e26.png)

### Create payment route by LSP

In the Lightning Network, the source node creates a payment route to the destination node and initiates the transfer.  
Normally, it uses the route information collected by its own Lightning Node, so in some cases, it may not be able to create a payment route due to insufficient information.


Nayuta Wallet can send invoice information to the LSP server to create a payment route to the LSP.  
Before sending the invoice information, a dialog box will be displayed, so if you do not want to send the information, tap "Cancel" button to cancel the transmission error.

![image](https://user-images.githubusercontent.com/27330059/217190249-8dfa8292-67e6-47f5-b0cd-dadb3bc58559.png)

Send some information to the LSP server to create a payment route, but do not log any identifiable information.

* request log
  * SHA256 destination `node_id`
  * length of `route_hints`
  * `cltv_expiry`
  * failed channel pair(SHA256 `node_id`) of this payment
* error log
  * SHA256 destination `node_id`
  * retry count
  * last happened error(e.g. `FAILURE_REASON_NO_ROUTE`)