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

#### request log

* SHA256 destination `node_id`
* length of `route_hints`
* `cltv_expiry`
* failed channel pair(SHA256 `node_id`) of this payment

```
time="2023-02-06T06:11:44Z" level=debug msg="`QueryRoutes`: destination=0a1d3c782e8521a286a598c0dd10f02e7affe9252f19f4b6c7ae2091d28de1f0, route_hints_num=0, cltv_expiry=40"
time="2023-02-06T06:11:44Z" level=debug msg="  ignore pairs[0] from=4608598f52b7d364bab434d006858edea71f378288b715a5595095b9dc58a557, to=c636462afd2c7b4e810ac23e5d1eb9c9564d1051887a7f65a7bd78e47a1db4d6"
time="2023-02-06T06:11:44Z" level=debug msg="  ignore pairs[1] from=297521da91b4a792513898349e17ad4ea3bbd1ade3ba44e24de58c4fe985ad92, to=bfedfc994100c097b9e32bacfb8b1f9deeb065ab5c0391a73972ecbe7c25e3e2"
```

#### error log

* SHA256 destination `node_id`
* retry count
* last happened error(e.g. `FAILURE_REASON_NO_ROUTE`)

```
time="2023-02-06T06:11:49Z" level=info msg="REPORT: category=QueryRoutes, level=1, message=FAIL: hashed_destination=2f420f9c902df19ed4b8d18eeb4e97549b0e2977d3d684b4d1fc85fb86901208, errPairs=10, last_reason=FAILURE_REASON_NO_ROUTE"
```

## Receive
