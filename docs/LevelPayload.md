
# LevelPayload

当前关卡快照及版本号。下次请求可将 version 作为 v 参数。

## Properties

Name | Type
------------ | -------------
`version` | string
`levels` | [Array&lt;ArkLevelInfoV2&gt;](ArkLevelInfoV2.md)

## Example

```typescript
import type { LevelPayload } from 'zoot-plus-client'

// TODO: Update the object below with actual values
const example = {
  "version": null,
  "levels": null,
} satisfies LevelPayload

console.log(example)

// Convert the instance to a JSON string
const exampleJSON: string = JSON.stringify(example)
console.log(exampleJSON)

// Parse the JSON string back to an object
const exampleParsed = JSON.parse(exampleJSON) as LevelPayload
console.log(exampleParsed)
```

[[Back to top]](#) [[Back to API list]](../README.md#api-endpoints) [[Back to Model list]](../README.md#models) [[Back to README]](../README.md)


