The PaymentsResult contains the payment status, which indicates the outcome of the payment process. Below are the possible status codes you may encounter:

* STATUS_PAYMENT_CAPTURED: Indicates that the order was created successfully with the “SALE” action.
* STATUS_PAYMENT_AUTHORIZED: Indicates that the order was created successfully with the “AUTH” action.
* STATUS_PAYMENT_FAILED: Indicates that the payment was not successful on the payment gateway.
* STATUS_GENERIC_ERROR: Indicates possible issues on the client side, such as network inaccessibility or an unexpected error.
* STATUS_PAYMENT_PURCHASED: Indicates that the order was created successfully with the “PURCHASE” action.
* STATUS_POST_AUTH_REVIEW: Indicates that post-auth fraud review is pending.
* STATUS_PARTIAL_AUTH_DECLINED: Indicates that a payment was partially authorized but the customer declined the transaction.
* STATUS_PARTIAL_AUTH_DECLINE_FAILED: Indicates that a partially authorized payment was declined, and the authorization reversal failed due to downstream system errors.
* STATUS_PARTIALLY_AUTHORISED: Indicates that the payment was partially authorized, and the customer accepted the partially authorized transaction.