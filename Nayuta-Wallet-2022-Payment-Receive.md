# Payment and Receive on Lightning Network

## Payment

Nayuta Wallet can transfer with Lightning Network.

* Scan the invoice QR code with a camera
* Paste the invoice string from clipboard

![image](https://user-images.githubusercontent.com/27330059/217146459-f5c51515-535f-4394-b23a-8ae1aae00e26.png)

request log

```
time="2023-02-06T06:11:44Z" level=debug msg="`QueryRoutes`: destination=0a1d3c782e8521a286a598c0dd10f02e7affe9252f19f4b6c7ae2091d28de1f0, route_hints_num=0, cltv_expiry=40"
```

### error log

```
time="2023-02-06T06:11:49Z" level=info msg="REPORT: category=QueryRoutes, level=1, message=FAIL: hashed_destination=2f420f9c902df19ed4b8d18eeb4e97549b0e2977d3d684b4d1fc85fb86901208, errPairs=10, last_reason=FAILURE_REASON_NO_ROUTE"
```

## Receive
