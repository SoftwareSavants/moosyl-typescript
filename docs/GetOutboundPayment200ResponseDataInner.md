
# GetOutboundPayment200ResponseDataInner


## Properties

Name | Type
------------ | -------------
`id` | string
`environmentId` | string
`amount` | number
`fee` | number
`feeRate` | number
`method` | string
`walletProvider` | string
`phoneNumber` | string
`bankName` | string
`iban` | string
`recipientName` | string
`reference` | string
`description` | string
`metadata` | object
`idempotencyKey` | string
`status` | string
`providerReference` | string
`failureReason` | string
`sentAt` | [GetOutboundPayment200ResponseDataInnerSentAt](GetOutboundPayment200ResponseDataInnerSentAt.md)
`failedAt` | [GetOutboundPayment200ResponseDataInnerSentAt](GetOutboundPayment200ResponseDataInnerSentAt.md)
`cancelledAt` | [GetOutboundPayment200ResponseDataInnerSentAt](GetOutboundPayment200ResponseDataInnerSentAt.md)
`createdAt` | [GetOutboundPayment200ResponseDataInnerCreatedAt](GetOutboundPayment200ResponseDataInnerCreatedAt.md)
`updatedAt` | [GetOutboundPayment200ResponseDataInnerCreatedAt](GetOutboundPayment200ResponseDataInnerCreatedAt.md)

## Example

```typescript
import type { GetOutboundPayment200ResponseDataInner } from '@moosyl/sdk'

// TODO: Update the object below with actual values
const example = {
  "id": null,
  "environmentId": null,
  "amount": null,
  "fee": null,
  "feeRate": null,
  "method": null,
  "walletProvider": null,
  "phoneNumber": null,
  "bankName": null,
  "iban": null,
  "recipientName": null,
  "reference": null,
  "description": null,
  "metadata": null,
  "idempotencyKey": null,
  "status": null,
  "providerReference": null,
  "failureReason": null,
  "sentAt": null,
  "failedAt": null,
  "cancelledAt": null,
  "createdAt": null,
  "updatedAt": null,
} satisfies GetOutboundPayment200ResponseDataInner

console.log(example)

// Convert the instance to a JSON string
const exampleJSON: string = JSON.stringify(example)
console.log(exampleJSON)

// Parse the JSON string back to an object
const exampleParsed = JSON.parse(exampleJSON) as GetOutboundPayment200ResponseDataInner
console.log(exampleParsed)
```

[[Back to top]](#) [[Back to API list]](../README.md#api-endpoints) [[Back to Model list]](../README.md#models) [[Back to README]](../README.md)


