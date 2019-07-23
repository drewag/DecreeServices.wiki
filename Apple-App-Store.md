Communicate with the [Apple App Store API](https://developer.apple.com/library/archive/releasenotes/General/ValidateAppStoreReceipt/Chapters/ValidateRemotely.html).

**No configuration is necessary** because sandbox v.s. production servers is handled automatically.

Endpoints
============

Verify Receipt
----------------

Verify purchase receipts generated inside your app.

```swift
Apple.AppStore.VerifyReceipt().makeRequest(with: .init(receiptData: data)) { result in
    switch result {
    case .failure(let error):
        print(error)
    case .success(let output):
        print(output.receipt.inApp)
    }
}
```

You can see the format of the output here.

```swift
struct Output: Decodable {
    let receipt: Receipt

    struct Receipt: Codable {
        let inApp: [InApp]

        struct InApp {
            let quantity: Int
            let productId: String
            let transactionId: String
            let purchaseDate: Date
            let originalPurchaseDate: Date?
        }
    }
}
```

Essentially, the output has a receipt property that then has a list of in app purchase receipts. To better understand this output, see [Apple's documentation](https://developer.apple.com/library/archive/releasenotes/General/ValidateAppStoreReceipt/Chapters/ValidateRemotely.html).