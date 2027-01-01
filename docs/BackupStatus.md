
# BackupStatus


## Properties

Name | Type
------------ | -------------
`state` | string
`full` | boolean
`scanned` | number
`written` | number
`removed` | number
`unclassified` | number
`preservedOrphans` | number
`commit` | string

## Example

```typescript
import type { BackupStatus } from 'zoot-plus-client'

// TODO: Update the object below with actual values
const example = {
  "state": null,
  "full": null,
  "scanned": null,
  "written": null,
  "removed": null,
  "unclassified": null,
  "preservedOrphans": null,
  "commit": null,
} satisfies BackupStatus

console.log(example)

// Convert the instance to a JSON string
const exampleJSON: string = JSON.stringify(example)
console.log(exampleJSON)

// Parse the JSON string back to an object
const exampleParsed = JSON.parse(exampleJSON) as BackupStatus
console.log(exampleParsed)
```

[[Back to top]](#) [[Back to API list]](../README.md#api-endpoints) [[Back to Model list]](../README.md#models) [[Back to README]](../README.md)


