## Card Payment integration

The SDK provides a simple and secure API that allows users to complete payments using debit or credit cards through a secure payments page within a merchant app. To initiate the payment process on Android follow below steps.

#### Step 1: Retrieve URLs from the Order Creation Response

The necessary URLs are provided in the order creation response. Below is an example of the JSON response:

``` JSON
{
   "_id": "urn:order:6d7b8625-f86c-49d4-bb6f-252800fc1c5b",
   "_links": {
      ...
      "payment-authorization": {
            "href": "https://api-gateway-dev.ngenius-payments.com/transactions/paymentAuthorization"
        },
       "payment": {
            "href": "https://paypage-dev.ngenius-payments.com/?code=8b070e0a33039591"
        } 
   }
}
```

In the response:
-	payment-authorization.href provides the Authorization URL (authUrl).
-	payment.href provides the PayPage URL (payPageUrl).

#### Step 2: Create a PaymentsRequest

To start the payment flow, you need to create a PaymentsRequest object. This requires the Authorization URL and the PayPage URL, which can be found in the order creation response. The PaymentsRequest follows the builder pattern for object creation.

Example:

``` kotlin
val request = PaymentsRequest.builder()
    .gatewayAuthorizationUrl(authUrl)  // The authorization URL
    .payPageUrl(payPageUrl)            // The PayPage URL
    .build()
```

-	gatewayAuthorizationUrl corresponds to payment-authorization.href in the order creation response JSON.
-	payPageUrl corresponds to payment.href in the same JSON response.

#### Step 3: Initialize PaymentsLauncher

Once the PaymentsRequest is created, initialize the PaymentsLauncher to handle the payment flow. The launcher requires a callback to handle the payment result, which will return a PaymentsResult.

Example:

``` kotlin
// Create PaymentsLauncher instance
private val paymentsLauncher = PaymentsLauncher(this) { result ->
    // Handle the payment result of type [PaymentsResult]
}
```
#### Step 4: Handle Payment States

The PaymentsResult contains the payment status, which indicates the outcome of the payment process. Below are the possible status codes you may encounter, for more details about payment status refer to [PaymentsResult](https://github.com/network-international/payment-sdk-android/wiki/PaymentsResult)
#### Step 5: Launch the Payment Process

Now, use the PaymentsLauncher to start the payment flow by calling the launch() method with the PaymentsRequest object.

Example:

``` kotlin
// Launch the payment process
paymentsLauncher.launch(request)
```

## Jetpack Compose support

In Jetpack Compose, you can integrate the `PaymentsLauncher` using the `rememberPaymentsLauncher` function, which simplifies the management of the launcher and the payment result handling.

In your Composable function, create the `rememberPaymentsLauncher` which remembers an instance of PaymentsLauncher. You can then use this launcher to initiate the payment process.

Example:

``` kotlin
val paymentsLauncher by rememberPaymentsLauncher { result ->
    // Handle the payment result of type [PaymentsResult]
}
```
To start the payment flow, use the PaymentsLauncher.launch() method. Pass in the PaymentsRequest object containing the necessary URLs (Authorization and PayPage URLs) to initiate the payment process.

``` kotlin
paymentsLauncher.launch(request)
```
