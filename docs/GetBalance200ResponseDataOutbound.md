
# GetBalance200ResponseDataOutbound


## Properties

Name | Type
------------ | -------------
`enabled` | boolean
`feeRate` | number
`minFee` | number
`limits` | [GetBalance200ResponseDataOutboundLimits](GetBalance200ResponseDataOutboundLimits.md)
`dailyRemaining` | number

## Example

```typescript
import type { GetBalance200ResponseDataOutbound } from '@moosyl/sdk'

// TODO: Update the object below with actual values
const example = {
  "enabled": null,
  "feeRate": null,
  "minFee": null,
  "limits": null,
  "dailyRemaining": null,
} satisfies GetBalance200ResponseDataOutbound

console.log(example)

// Convert the instance to a JSON string
const exampleJSON: string = JSON.stringify(example)
console.log(exampleJSON)

// Parse the JSON string back to an object
const exampleParsed = JSON.parse(exampleJSON) as GetBalance200ResponseDataOutbound
console.log(exampleParsed)
```

[[Back to top]](#) [[Back to API list]](../README.md#api-endpoints) [[Back to Model list]](../README.md#models) [[Back to README]](../README.md)


