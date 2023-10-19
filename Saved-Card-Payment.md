> **Warning:** This feature is available in version 3.1.0, but it is still in its early stages. Users may encounter bugs and issues while using it.

### Saved Card payment

To facilitate a saved card payment, it is necessary to include the saved card token in the request body when creating an order through the API. You can achieve this by utilizing the SavedCard class to create an instance that will be subsequently passed in the order request body.

```json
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

If recaptureCsc is set to true, you will be redirected to a payment page where you must enter the CVV to initiate the payment.

Once you have obtained the order object, you can initiate the payment using the launchSavedCardPayment method from the PaymentClient. This function necessitates the order and a request code, which is vital for receiving callbacks in onActivityResult within your activity or fragment.

```kotlin
val paymentClient = PaymentClient(context = activity, serviceId = "your service id")

paymentClient.launchSavedCardPayment(order = order, code = ACTIVITY_RESULT_REQUEST_CODE)

```

In the onActivityResult method, you will receive information regarding the success or failure of the payment.

```kotlin
override fun onActivityResult(requestCode: Int, resultCode: Int, data: Intent?) {
    super.onActivityResult(requestCode, resultCode, data)
    if (requestCode == ACTIVITY_RESULT_REQUEST_CODE) {
        when (resultCode) {
            Activity.RESULT_OK -> {
                val data = CardPaymentData.getFromIntent(data!!)
                when (data.code) {
                    CardPaymentData.STATUS_PAYMENT_AUTHORIZED,
                    CardPaymentData.STATUS_PAYMENT_PURCHASED,
                    CardPaymentData.STATUS_PAYMENT_CAPTURED -> {
                        // The payment was successful
                    }
                    CardPaymentData.STATUS_PAYMENT_FAILED -> {
                        // The payment failed
                    }
                    CardPaymentData.STATUS_GENERIC_ERROR -> {
                        // A generic error occurred
                    }
                    else -> IllegalArgumentException("Unknown payment response (${data.reason})")
                }
            }
            Activity.RESULT_CANCELED -> {
                // The payment was canceled
            }
        }
    }
}

```

If you are creating a custom UI to capture CVV, then you can use the below function to pass CVV to skip the pay page.

```kotlin
val paymentClient = PaymentClient(context = activity, serviceId = "your service id")
paymentClient.launchSavedCardPayment(order = order, cvv = "123", code = ACTIVITY_RESULT_REQUEST_CODE)
```
