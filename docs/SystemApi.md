# SystemApi

All URIs are relative to *http://localhost:8848*

| Method | HTTP request | Description |
|------------- | ------------- | -------------|
| [**getIntraProcessCacheStat**](SystemApi.md#getintraprocesscachestat) | **GET** /cache/stat | 返回进程内缓存统计信息 |
| [**getSystemVersion**](SystemApi.md#getsystemversion) | **GET** /version | 获取服务版本 |
| [**test**](SystemApi.md#test) | **GET** / | 检查服务是否就绪 |



## getIntraProcessCacheStat

> MaaResultMapStringCacheStatInfo getIntraProcessCacheStat()

返回进程内缓存统计信息

返回进程内缓存统计信息

### Example

```ts
import {
  Configuration,
  SystemApi,
} from 'zoot-plus-client';
import type { GetIntraProcessCacheStatRequest } from 'zoot-plus-client';

async function example() {
  console.log("🚀 Testing zoot-plus-client SDK...");
  const api = new SystemApi();

  try {
    const data = await api.getIntraProcessCacheStat();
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

[**MaaResultMapStringCacheStatInfo**](MaaResultMapStringCacheStatInfo.md)

### Authorization

No authorization required

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: `application/json`


### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
| **200** | 按缓存名称分组的命中、加载和淘汰统计 |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#api-endpoints) [[Back to Model list]](../README.md#models) [[Back to README]](../README.md)


## getSystemVersion

> MaaResultMaaSystemInfo getSystemVersion()

获取服务版本

获取服务版本

### Example

```ts
import {
  Configuration,
  SystemApi,
} from 'zoot-plus-client';
import type { GetSystemVersionRequest } from 'zoot-plus-client';

async function example() {
  console.log("🚀 Testing zoot-plus-client SDK...");
  const api = new SystemApi();

  try {
    const data = await api.getSystemVersion();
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

[**MaaResultMaaSystemInfo**](MaaResultMaaSystemInfo.md)

### Authorization

No authorization required

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: `application/json`


### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
| **200** | 构建版本和 Git 提交信息 |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#api-endpoints) [[Back to Model list]](../README.md#models) [[Back to README]](../README.md)


## test

> MaaResult test()

检查服务是否就绪

检查服务是否就绪

### Example

```ts
import {
  Configuration,
  SystemApi,
} from 'zoot-plus-client';
import type { TestRequest } from 'zoot-plus-client';

async function example() {
  console.log("🚀 Testing zoot-plus-client SDK...");
  const api = new SystemApi();

  try {
    const data = await api.test();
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

[**MaaResult**](MaaResult.md)

### Authorization

No authorization required

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: `application/json`


### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
| **200** | 服务运行提示 |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#api-endpoints) [[Back to Model list]](../README.md#models) [[Back to README]](../README.md)

