
# RecommendationResult


## Properties

Name | Type
------------ | -------------
`generatedAt` | string
`algorithmVersion` | number
`operationCount` | number
`familyCount` | number
`invalidCount` | number
`categories` | Array&lt;string&gt;
`activities` | Array&lt;string&gt;
`stages` | [Array&lt;RecommendationStage&gt;](RecommendationStage.md)
`recommendations` | [Array&lt;OperatorRecommendation&gt;](OperatorRecommendation.md)

## Example

```typescript
import type { RecommendationResult } from 'zoot-plus-client'

// TODO: Update the object below with actual values
const example = {
  "generatedAt": null,
  "algorithmVersion": null,
  "operationCount": null,
  "familyCount": null,
  "invalidCount": null,
  "categories": null,
  "activities": null,
  "stages": null,
  "recommendations": null,
} satisfies RecommendationResult

console.log(example)

// Convert the instance to a JSON string
const exampleJSON: string = JSON.stringify(example)
console.log(exampleJSON)

// Parse the JSON string back to an object
const exampleParsed = JSON.parse(exampleJSON) as RecommendationResult
console.log(exampleParsed)
```

[[Back to top]](#) [[Back to API list]](../README.md#api-endpoints) [[Back to Model list]](../README.md#models) [[Back to README]](../README.md)


