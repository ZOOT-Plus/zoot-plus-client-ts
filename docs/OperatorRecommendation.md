
# OperatorRecommendation


## Properties

Name | Type
------------ | -------------
`operator` | [RecommendationOperator](RecommendationOperator.md)
`score` | number
`stageCount` | number
`familyCount` | number
`recentStageCount` | number
`recentFamilyCount` | number
`status` | string
`branches` | [Array&lt;TrainingBranch&gt;](TrainingBranch.md)
`sources` | [Array&lt;RecommendationSource&gt;](RecommendationSource.md)

## Example

```typescript
import type { OperatorRecommendation } from 'zoot-plus-client'

// TODO: Update the object below with actual values
const example = {
  "operator": null,
  "score": null,
  "stageCount": null,
  "familyCount": null,
  "recentStageCount": null,
  "recentFamilyCount": null,
  "status": null,
  "branches": null,
  "sources": null,
} satisfies OperatorRecommendation

console.log(example)

// Convert the instance to a JSON string
const exampleJSON: string = JSON.stringify(example)
console.log(exampleJSON)

// Parse the JSON string back to an object
const exampleParsed = JSON.parse(exampleJSON) as OperatorRecommendation
console.log(exampleParsed)
```

[[Back to top]](#) [[Back to API list]](../README.md#api-endpoints) [[Back to Model list]](../README.md#models) [[Back to README]](../README.md)


