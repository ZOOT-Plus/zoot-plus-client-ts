
# RecommendationSource


## Properties

Name | Type
------------ | -------------
`id` | number
`title` | string
`stageId` | string
`firstPublishedAt` | string
`likes` | number
`dislikes` | number
`views` | number
`quality` | number
`alternative` | boolean

## Example

```typescript
import type { RecommendationSource } from 'zoot-plus-client'

// TODO: Update the object below with actual values
const example = {
  "id": null,
  "title": null,
  "stageId": null,
  "firstPublishedAt": null,
  "likes": null,
  "dislikes": null,
  "views": null,
  "quality": null,
  "alternative": null,
} satisfies RecommendationSource

console.log(example)

// Convert the instance to a JSON string
const exampleJSON: string = JSON.stringify(example)
console.log(exampleJSON)

// Parse the JSON string back to an object
const exampleParsed = JSON.parse(exampleJSON) as RecommendationSource
console.log(exampleParsed)
```

[[Back to top]](#) [[Back to API list]](../README.md#api-endpoints) [[Back to Model list]](../README.md#models) [[Back to README]](../README.md)


