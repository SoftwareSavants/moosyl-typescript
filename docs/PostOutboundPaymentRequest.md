
# PostOutboundPaymentRequest


## Properties

Name | Type
------------ | -------------
`amount` | [PostOutboundPaymentRequestAmount](PostOutboundPaymentRequestAmount.md)
`feeMode` | string
`method` | string
`walletProvider` | string
`phoneNumber` | string
`bankName` | string
`iban` | string
`recipientName` | string
`reference` | string
`description` | string
`metadata` | object

## Example

```typescript
import type { PostOutboundPaymentRequest } from '@moosyl/sdk'

// TODO: Update the object below with actual values
const example = {
  "amount": null,
  "feeMode": null,
  "method": null,
  "walletProvider": null,
  "phoneNumber": null,
  "bankName": null,
  "iban": null,
  "recipientName": null,
  "reference": null,
  "description": null,
  "metadata": null,
} satisfies PostOutboundPaymentRequest

console.log(example)

// Convert the instance to a JSON string
const exampleJSON: string = JSON.stringify(example)
console.log(exampleJSON)

// Parse the JSON string back to an object
const exampleParsed = JSON.parse(exampleJSON) as PostOutboundPaymentRequest
console.log(exampleParsed)
```

[[Back to top]](#) [[Back to API list]](../README.md#api-endpoints) [[Back to Model list]](../README.md#models) [[Back to README]](../README.md)


