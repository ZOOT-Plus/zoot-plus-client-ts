
# CopilotCUDRequest

type 指定作业类型：PRTS 为自动化脚本，VIDEO 为视频。省略或传 null 时按 PRTS 处理。

## Properties

Name | Type
------------ | -------------
`id` | number
`content` | string
`status` | string
`type` | string

## Example

```typescript
import type { CopilotCUDRequest } from 'zoot-plus-client'

// TODO: Update the object below with actual values
const example = {
  "id": null,
  "content": null,
  "status": null,
  "type": null,
} satisfies CopilotCUDRequest

console.log(example)

// Convert the instance to a JSON string
const exampleJSON: string = JSON.stringify(example)
console.log(exampleJSON)

// Parse the JSON string back to an object
const exampleParsed = JSON.parse(exampleJSON) as CopilotCUDRequest
console.log(exampleParsed)
```

[[Back to top]](#) [[Back to API list]](../README.md#api-endpoints) [[Back to Model list]](../README.md#models) [[Back to README]](../README.md)


