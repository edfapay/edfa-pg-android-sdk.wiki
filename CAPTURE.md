This page describes the EdfaPg Android SDK CAPTURE Adapter.

## Overview

CAPTURE request is used to submit previously authorized transaction (created by SALE request with parameter auth = Y).

Hold funds will be transferred to Merchants account. 

![](https://github.com/edfapay/edfa-pg-android-sdk-code/blob/master/media/capture.gif)

## CAPTURE

1. The CAPTURE Adapter operation method based on the cardholder data:

```kotlin
/**
 * @param transactionId transaction ID in the Payment Platform. UUID format value.
 * @param payerEmail customer’s email. String up to 256 characters.
 * @param cardNumber the credit card number.
 * @param amount the amount for capture. Only one partial capture is allowed. Numbers in the form XXXX.XX (without leading zeros).
 * @param callback the [EdfaPgCaptureCallback].
 */
fun execute(
    @NonNull
    transactionId: String,
    @NonNull
    payerEmail: String,
    @NonNull
    cardNumber: String,
    @Nullable
    amount: Double?,
    @NonNull
    callback: EdfaPgCaptureCallback
)
```

2. The CAPTURE Adapter operation method based on the hash data:
```kotlin
/**
 * @param transactionId transaction ID in the Payment Platform. UUID format value.
 * @param hash special signature to validate your request to payment platform.
 * @param amount the amount for capture. Only one partial capture is allowed. Numbers in the form XXXX.XX (without leading zeros).
 * @param callback the [EdfaPgCaptureCallback].
 */
fun execute(
    @NonNull
    transactionId: String,
    @NonNull
    hash: String,
    @Nullable
    amount: Double?,
    @NonNull
    callback: EdfaPgCaptureCallback
)
```
 
3. The `EdfaPgCaptureCallback` results:

| Result | Description |
|-|-|
| `EdfaPgCaptureResult.Success` | success result. |
| `EdfaPgCaptureResult.Decline` | result with the decline reason. |

#### [Go to CREDITVOID](https://github.com/edfapay/edfa-pg-android-sdk-code/wiki/CREDITVOID)