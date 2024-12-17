## Saved Card Payment Integration

To facilitate payments using saved cards, you need to include the saved card token in the request body when creating an order through the API. This is done by utilizing the SavedCard class to create an instance, which will then be passed in the order request body.

#### Example Request Body

``` JSON
{
  "action": "SALE",
  "amount": {
    "currencyCode": "AED",
    "value": 140
  },
  "savedCard": {
    "maskedPan": "230377******0275",
    "expiry": "2025-08",
    "cardholderName": "test",
    "scheme": "MASTERCARD",
    "cardToken": "card token",
    "recaptureCsc": false
  }
}
```

- maskedPan: Displays the masked PAN (Primary Account Number) of the saved card.
- expiry: Card expiration date in YYYY-MM format.
- cardholderName: The name of the cardholder.
- scheme: The card scheme, e.g., MASTERCARD or VISA.
- cardToken: The token associated with the saved card for processing the payment.
- recaptureCsc: If set to true, you will be redirected to a payment page to enter the CVV. If set to false, the CVV will be processed without redirection.

#### Recapture CVV

If recaptureCsc is set to true, the user will be redirected to a payment page to enter the CVV (Card Verification Value). If you plan to collect the CVV on your own UI, you can skip the CVV PayPage.

#### Step 1: Retrieve URLs from the Order Creation Response

After creating an order, you’ll receive a response with necessary URLs. Below is an example of the JSON response:

``` JSON
{
   "_id": "urn:order:6d7b8625-f86c-49d4-bb6f-252800fc1c5b",
   "_links": {
      "payment-authorization": {
            "href": "https://api-gateway-dev.ngenius-payments.com/transactions/paymentAuthorization"
        },
       "payment": {
            "href": "https://paypage-dev.ngenius-payments.com/?code=8b070e0a33039591"
        }
   }
}
```

- payment-authorization.href provides the Authorization URL (authUrl).
- payment.href provides the PayPage URL (payPageUrl).

#### Step 2: Create SavedCardPaymentRequest

To initiate the payment flow, create a SavedCardPaymentRequest object, which requires the Authorization URL and PayPage URL from the order creation response. This request follows the builder pattern for easier construction.

Example:

``` kotlin
SavedCardPaymentRequest.builder()
    .gatewayAuthorizationUrl(authUrl)  // The authorization URL
    .payPageUrl(payPageUrl)            // The PayPage URL
    .setCvv(cvv)                       // Optionally set the CVV if bypassing PayPage
    .build()
```

- gatewayAuthorizationUrl: Corresponds to payment-authorization.href in the order creation response JSON.
- payPageUrl: Corresponds to payment.href in the same JSON response.
- setCvv(cvv): If you collect the CVV in your app and want to skip the CVV PayPage, you can pass the CVV directly here.

#### Step 3: Initialize SavedCardPaymentLauncher

Once the SavedCardPaymentRequest is created, initialize the SavedCardPaymentLauncher to handle the payment process. The launcher requires a callback to handle the payment result, which will return a [PaymentsResult](https://github.com/network-international/payment-sdk-android/wiki/PaymentsResult).

Example:

``` kotlin

private val savedCardPaymentLauncher = SavedCardPaymentLauncher(this) { result ->
    // Handle the payment result of type [PaymentsResult]
}
```

#### Step 4: Launch the Payment Process

Now, use the SavedCardPaymentLauncher to start the payment flow by calling the launch() method with the SavedCardPaymentRequest object. This will trigger the payment process and you can handle the result accordingly.

Example:

``` kotlin
// Launch the payment process
savedCardPaymentLauncher.launch(request)
```

## Jetpack Compose support

In Jetpack Compose, you can integrate the `SavedCardPaymentLauncher` using the `rememberSavedCardPaymentLauncher` function, which simplifies the management of the launcher and the payment result handling.

In your Composable function, create the `rememberSavedCardPaymentLauncher` which remembers an instance of PaymentsLauncher. You can then use this launcher to initiate the payment process.

Example:

``` kotlin
val launcher by rememberSavedCardPaymentLauncher { result ->
    // Handle the payment result of type [PaymentsResult]
}
```
To start the payment flow, use the PaymentsLauncher.launch() method. Pass in the PaymentsRequest object containing the necessary URLs (Authorization and PayPage URLs) to initiate the payment process.

``` kotlin
launcher.launch(request)
```
