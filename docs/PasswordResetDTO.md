
# PasswordResetDTO

使用邮箱验证码重置密码，无需原密码。

## Properties

Name | Type
------------ | -------------
`email` | string
`activeCode` | string
`password` | string

## Example

```typescript
import type { PasswordResetDTO } from 'zoot-plus-client'

// TODO: Update the object below with actual values
const example = {
  "email": null,
  "activeCode": null,
  "password": null,
} satisfies PasswordResetDTO

console.log(example)

// Convert the instance to a JSON string
const exampleJSON: string = JSON.stringify(example)
console.log(exampleJSON)

// Parse the JSON string back to an object
const exampleParsed = JSON.parse(exampleJSON) as PasswordResetDTO
console.log(exampleParsed)
```

[[Back to top]](#) [[Back to API list]](../README.md#api-endpoints) [[Back to Model list]](../README.md#models) [[Back to README]](../README.md)


