v0.4.3

## FAILURE_REASON_NO_ROUTE

There are several possible reasons.  
[medium - Nayuta_en](https://medium.com/nayuta-en/lightning-network-no-route-3064105e5eda)

### max fee rate

The maximum Lightning relay fee is 0.1% of the remittance amount by default (or 1sats if the fee is less than 1sats).  
If the remittance amount is low, you may get FAILURE_REASON_NO_ROUTE error due to insufficient fee.

This may be improved by changing the Max Fee Rate value in Settings.  

[[https://github.com/nayutaco/Support/blob/main/NayutaCore/images/settings/max_fee_rate.png]]