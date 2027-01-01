# WebhookApi

All URIs are relative to *http://localhost:8848*

| Method | HTTP request | Description |
|------------- | ------------- | -------------|
| [**backupAllCopilots**](WebhookApi.md#backupallcopilots) | **POST** /webhook/copilots/backup/full | 触发全量作业备份 |
| [**getCopilotBackupStatus**](WebhookApi.md#getcopilotbackupstatus) | **GET** /webhook/copilots/backup/status | 本实例最近一次作业备份状态 |
| [**levelOpenStatusUpdate**](WebhookApi.md#levelopenstatusupdate) | **POST** /webhook/levels/open-status/sync |  |
| [**levelsUpdate**](WebhookApi.md#levelsupdate) | **POST** /webhook/levels/sync |  |
| [**syncCopilots**](WebhookApi.md#synccopilots) | **POST** /webhook/copilots/sync |  |



## backupAllCopilots

> backupAllCopilots()

触发全量作业备份

### Example

```ts
import {
  Configuration,
  WebhookApi,
} from 'zoot-plus-client';
import type { BackupAllCopilotsRequest } from 'zoot-plus-client';

async function example() {
  console.log("🚀 Testing zoot-plus-client SDK...");
  const config = new Configuration({ 
    // To configure API key authorization: API_Key
    apiKey: "YOUR API KEY",
  });
  const api = new WebhookApi(config);

  try {
    const data = await api.backupAllCopilots();
    console.log(data);
  } catch (error) {
    console.error(error);
  }
}

// Run the test
example().catch(console.error);
```

### Parameters

This endpoint does not need any parameter.

### Return type

`void` (Empty response body)

### Authorization

[API_Key](../README.md#API_Key)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: Not defined


### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
| **202** | 已受理 |  -  |
| **409** | 备份正在执行 |  -  |
| **503** | 备份不可用 |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#api-endpoints) [[Back to Model list]](../README.md#models) [[Back to README]](../README.md)


## getCopilotBackupStatus

> MaaResultBackupStatus getCopilotBackupStatus()

本实例最近一次作业备份状态

### Example

```ts
import {
  Configuration,
  WebhookApi,
} from 'zoot-plus-client';
import type { GetCopilotBackupStatusRequest } from 'zoot-plus-client';

async function example() {
  console.log("🚀 Testing zoot-plus-client SDK...");
  const config = new Configuration({ 
    // To configure API key authorization: API_Key
    apiKey: "YOUR API KEY",
  });
  const api = new WebhookApi(config);

  try {
    const data = await api.getCopilotBackupStatus();
    console.log(data);
  } catch (error) {
    console.error(error);
  }
}

// Run the test
example().catch(console.error);
```

### Parameters

This endpoint does not need any parameter.

### Return type

[**MaaResultBackupStatus**](MaaResultBackupStatus.md)

### Authorization

[API_Key](../README.md#API_Key)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: `application/json`


### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
| **200** | OK |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#api-endpoints) [[Back to Model list]](../README.md#models) [[Back to README]](../README.md)


## levelOpenStatusUpdate

> levelOpenStatusUpdate()



### Example

```ts
import {
  Configuration,
  WebhookApi,
} from 'zoot-plus-client';
import type { LevelOpenStatusUpdateRequest } from 'zoot-plus-client';

async function example() {
  console.log("🚀 Testing zoot-plus-client SDK...");
  const config = new Configuration({ 
    // To configure API key authorization: API_Key
    apiKey: "YOUR API KEY",
  });
  const api = new WebhookApi(config);

  try {
    const data = await api.levelOpenStatusUpdate();
    console.log(data);
  } catch (error) {
    console.error(error);
  }
}

// Run the test
example().catch(console.error);
```

### Parameters

This endpoint does not need any parameter.

### Return type

`void` (Empty response body)

### Authorization

[API_Key](../README.md#API_Key)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: Not defined


### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
| **200** | OK |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#api-endpoints) [[Back to Model list]](../README.md#models) [[Back to README]](../README.md)


## levelsUpdate

> levelsUpdate()



### Example

```ts
import {
  Configuration,
  WebhookApi,
} from 'zoot-plus-client';
import type { LevelsUpdateRequest } from 'zoot-plus-client';

async function example() {
  console.log("🚀 Testing zoot-plus-client SDK...");
  const config = new Configuration({ 
    // To configure API key authorization: API_Key
    apiKey: "YOUR API KEY",
  });
  const api = new WebhookApi(config);

  try {
    const data = await api.levelsUpdate();
    console.log(data);
  } catch (error) {
    console.error(error);
  }
}

// Run the test
example().catch(console.error);
```

### Parameters

This endpoint does not need any parameter.

### Return type

`void` (Empty response body)

### Authorization

[API_Key](../README.md#API_Key)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: Not defined


### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
| **200** | OK |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#api-endpoints) [[Back to Model list]](../README.md#models) [[Back to README]](../README.md)


## syncCopilots

> syncCopilots()



### Example

```ts
import {
  Configuration,
  WebhookApi,
} from 'zoot-plus-client';
import type { SyncCopilotsRequest } from 'zoot-plus-client';

async function example() {
  console.log("🚀 Testing zoot-plus-client SDK...");
  const config = new Configuration({ 
    // To configure API key authorization: API_Key
    apiKey: "YOUR API KEY",
  });
  const api = new WebhookApi(config);

  try {
    const data = await api.syncCopilots();
    console.log(data);
  } catch (error) {
    console.error(error);
  }
}

// Run the test
example().catch(console.error);
```

### Parameters

This endpoint does not need any parameter.

### Return type

`void` (Empty response body)

### Authorization

[API_Key](../README.md#API_Key)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: Not defined


### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
| **202** | Accepted |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#api-endpoints) [[Back to Model list]](../README.md#models) [[Back to README]](../README.md)

