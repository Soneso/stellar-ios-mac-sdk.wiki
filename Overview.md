# Soneso Swift Stellar SDK


The Swift Stellar SDK by Soneso facilitates integration with the Stellar Horizon API server and submission of Stellar transactions from your iOS or macOS app. It has two main uses: querying Horizon and building, signing, and submitting transactions to the Stellar network.


## Querying Horizon

The sdk gives you access to all the endpoints exposed by Horizon.

The StellarSDK class provides access to the SDK services. Each service represents a main request type such as: accounts, effects, operations and so on.

First, the StellarSDK class has to be initialized. The constructor accepts a Horizon URL as a parameter. If the StellarSDK class is initialized without a specific Horizon URL it will connect to the testnet instance of Horizon provided by Stellar.org.

```swift

let sdk = StellarSDK()

sdk.accounts.getAccountDetails(accountId: "GAWE7LGEFNRN3QZL5ILVLYKKKGGVYCXXDCIBUJ3RVOC2ZWW6WLGK76TJ") { (response) -> (Void) in
    switch response {
        case .success(let accountResponse):
            print("Account ID: \(accountResponse.accountId)")
            print("Account Sequence: \(accountResponse.sequenceNumber)")
            for balance in accountResponse.balances {
                if balance.assetType == AssetTypeAsString.NATIVE {
                    print("Account balance: \(balance.balance) XLM")
                } else {
                    print("Account balance: \(balance.balance) \(balance.assetCode!) of issuer: \(balance.assetIssuer!)")
                }
            }
        case .failure(let error):
            print(error.localizedDescription)
        }
    }
}
 
```
## Building requests

You can use the Transaction class to create the requests to send to Horizon. 