# ArkLevelControllerApi

All URIs are relative to *http://localhost:8848*

| Method | HTTP request | Description |
|------------- | ------------- | -------------|
| [**getLevelVersions**](ArkLevelControllerApi.md#getlevelversions) | **GET** /arknights/level/v2/version | 获取关卡数据版本号（v2） |
| [**getLevels**](ArkLevelControllerApi.md#getlevels) | **GET** /arknights/level | 获取关卡数据 |
| [**getLevelsV2**](ArkLevelControllerApi.md#getlevelsv2) | **GET** /arknights/level/v2 | 获取关卡数据（v2，内容寻址） |



## getLevelVersions

> MaaResultLevelVersions getLevelVersions()

获取关卡数据版本号（v2）

分别返回完整和精简快照的版本号，供关卡查询的 v 参数使用。

### Example

```ts
import {
  Configuration,
  ArkLevelControllerApi,
} from 'zoot-plus-client';
import type { GetLevelVersionsRequest } from 'zoot-plus-client';

async function example() {
  console.log("🚀 Testing zoot-plus-client SDK...");
  const api = new ArkLevelControllerApi();

  try {
    const data = await api.getLevelVersions();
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

[**MaaResultLevelVersions**](MaaResultLevelVersions.md)

### Authorization

No authorization required

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: `application/json`


### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
| **200** | 关卡数据版本号 |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#api-endpoints) [[Back to Model list]](../README.md#models) [[Back to README]](../README.md)


## getLevels

> MaaResultListArkLevelInfo getLevels()

获取关卡数据

### Example

```ts
import {
  Configuration,
  ArkLevelControllerApi,
} from 'zoot-plus-client';
import type { GetLevelsRequest } from 'zoot-plus-client';

async function example() {
  console.log("🚀 Testing zoot-plus-client SDK...");
  const api = new ArkLevelControllerApi();

  try {
    const data = await api.getLevels();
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

[**MaaResultListArkLevelInfo**](MaaResultListArkLevelInfo.md)

### Authorization

No authorization required

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: `application/json`


### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
| **200** | 关卡数据 |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#api-endpoints) [[Back to Model list]](../README.md#models) [[Back to README]](../README.md)


## getLevelsV2

> MaaResultLevelPayload getLevelsV2(v, lite, withSize)

获取关卡数据（v2，内容寻址）

v 仅用于缓存，不查询历史快照。lite&#x3D;true 只返回近三个月同步的关卡，withSize&#x3D;true 附带地图尺寸。  按 v、lite、withSize 的顺序传参，开关只在启用时写作 true。v 匹配且写法规范时缓存一年，否则缓存 60 秒。  If-None-Match 命中时返回 304，无响应体。

### Example

```ts
import {
  Configuration,
  ArkLevelControllerApi,
} from 'zoot-plus-client';
import type { GetLevelsV2Request } from 'zoot-plus-client';

async function example() {
  console.log("🚀 Testing zoot-plus-client SDK...");
  const api = new ArkLevelControllerApi();

  const body = {
    // string (optional)
    v: v_example,
    // boolean (optional)
    lite: true,
    // boolean (optional)
    withSize: true,
  } satisfies GetLevelsV2Request;

  try {
    const data = await api.getLevelsV2(body);
    console.log(data);
  } catch (error) {
    console.error(error);
  }
}

// Run the test
example().catch(console.error);
```

### Parameters


| Name | Type | Description  | Notes |
|------------- | ------------- | ------------- | -------------|
| **v** | `string` |  | [Optional] [Defaults to `undefined`] |
| **lite** | `boolean` |  | [Optional] [Defaults to `false`] |
| **withSize** | `boolean` |  | [Optional] [Defaults to `false`] |

### Return type

[**MaaResultLevelPayload**](MaaResultLevelPayload.md)

### Authorization

No authorization required

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: `application/json`


### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
| **200** | 关卡数据（版本化缓存） |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#api-endpoints) [[Back to Model list]](../README.md#models) [[Back to README]](../README.md)

