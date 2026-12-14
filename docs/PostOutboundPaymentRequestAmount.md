
# PostOutboundPaymentRequestAmount

In whole MRU. With feeMode \"on_top\" (the default) it\'s what the recipient receives, between 100 and 500000, and the fee is added on top. With \"included\" it\'s the total taken from your balance, and the recipient receives it minus the fee.

## Properties

Name | Type
------------ | -------------

## Example

```typescript
import type { PostOutboundPaymentRequestAmount } from '@moosyl/sdk'

// TODO: Update the object below with actual values
const example = {
} satisfies PostOutboundPaymentRequestAmount

console.log(example)

// Convert the instance to a JSON string
const exampleJSON: string = JSON.stringify(example)
console.log(exampleJSON)

// Parse the JSON string back to an object
const exampleParsed = JSON.parse(exampleJSON) as PostOutboundPaymentRequestAmount
console.log(exampleParsed)
```

[[Back to top]](#) [[Back to API list]](../README.md#api-endpoints) [[Back to Model list]](../README.md#models) [[Back to README]](../README.md)


