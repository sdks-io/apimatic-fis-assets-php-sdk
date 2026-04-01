# Asset Information

```php
$assetInformationApi = $client->getAssetInformationApi();
```

## Class Name

`AssetInformationApi`

## Methods

* [Search Identifiers](../../doc/controllers/asset-information.md#search-identifiers)
* [Get Code List](../../doc/controllers/asset-information.md#get-code-list)
* [Get Assets Lookup](../../doc/controllers/asset-information.md#get-assets-lookup)
* [Get Assets](../../doc/controllers/asset-information.md#get-assets)


# Search Identifiers

There is a maximum of 5 values that will be returned to the user. These are the available Search Identifiers used in the lookup API.

```php
function searchIdentifiers(string $uuid): ApiResponse
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `uuid` | `string` | Header, Required | Unique request identifier |

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `getResult()` method on this instance returns the response data which is of type [`SearchIdentifiers`](../../doc/models/search-identifiers.md).

## Example Usage

```php
$uuid = 'f6c7f7cc-a3d5-47dd-8788-7aa522a3cce1';

$assetInformationApi = $client->getAssetInformationApi();
$apiResponse = $assetInformationApi->searchIdentifiers($uuid);

// Extracting response status code
var_dump($apiResponse->getStatusCode());
// Extracting response headers
var_dump($apiResponse->getHeaders());

if ($apiResponse->isSuccess()) {
    echo 'SearchIdentifiers:';
    var_dump($apiResponse->getResult());
} else {
    $error = $apiResponse->getResult();
    var_dump($error);
}
```

## Errors

| HTTP Status Code | Error Description | Exception Class |
|  --- | --- | --- |
| 400 | Bad Request | [`BaseErrorModelException`](../../doc/models/base-error-model-exception.md) |
| 401 | Unauthorized | [`BaseErrorModelException`](../../doc/models/base-error-model-exception.md) |
| 422 | Unprocessable Content | [`BaseErrorModelException`](../../doc/models/base-error-model-exception.md) |
| 500 | Internal Server Error | [`BaseErrorModelException`](../../doc/models/base-error-model-exception.md) |


# Get Code List

Returns all results for the code type (i.e. country) entered. The results include codes and descriptions for the entered code type.

```php
function getCodeList(string $uuid, string $codeType): ApiResponse
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `uuid` | `string` | Header, Required | Unique request identifier |
| `codeType` | `string` | Template, Required | Code Type<br><br>**Constraints**: *Maximum Length*: `25` |

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `getResult()` method on this instance returns the response data which is of type [`CodeAssetTypeList`](../../doc/models/code-asset-type-list.md).

## Example Usage

```php
$uuid = 'b927d2df-32c2-4ff6-b95d-403258e438a3';

$codeType = 'ASSET_TYPE';

$assetInformationApi = $client->getAssetInformationApi();
$apiResponse = $assetInformationApi->getCodeList(
    $uuid,
    $codeType
);

// Extracting response status code
var_dump($apiResponse->getStatusCode());
// Extracting response headers
var_dump($apiResponse->getHeaders());

if ($apiResponse->isSuccess()) {
    echo 'CodeAssetTypeList:';
    var_dump($apiResponse->getResult());
} else {
    $error = $apiResponse->getResult();
    var_dump($error);
}
```

## Errors

| HTTP Status Code | Error Description | Exception Class |
|  --- | --- | --- |
| 400 | Bad Request | [`BaseErrorModelException`](../../doc/models/base-error-model-exception.md) |
| 401 | Unauthorized | [`BaseErrorModelException`](../../doc/models/base-error-model-exception.md) |
| 422 | Unprocessable Content | [`BaseErrorModelException`](../../doc/models/base-error-model-exception.md) |
| 500 | Internal Server Error | [`BaseErrorModelException`](../../doc/models/base-error-model-exception.md) |


# Get Assets Lookup

Provides the user with a detailed listing of values associated with each asset included in the search string. The user will be able to search across multiple search identifiers(retrieved from the GET Search Identifiers API), with multiple asset ids.

```php
function getAssetsLookup(string $uuid, ?AssetLookUp $body = null): ApiResponse
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `uuid` | `string` | Header, Required | Unique request identifier |
| `body` | [`?AssetLookUp`](../../doc/models/asset-look-up.md) | Body, Optional | input |

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `getResult()` method on this instance returns the response data which is of type [`AssetLookUpResult`](../../doc/models/asset-look-up-result.md).

## Example Usage

```php
$uuid = '73a20683-03f2-4425-8093-d757101d1746';

$body = AssetLookUpBuilder::init(
    1
)
    ->searchIdentifier('CUSIP Number')
    ->searchValue('12345ABC')
    ->asOfDate(DateTimeHelper::fromSimpleDate('2025-05-25'))
    ->assetType('Facility')
    ->subAssetType('Term Loan')
    ->build();

$assetInformationApi = $client->getAssetInformationApi();
$apiResponse = $assetInformationApi->getAssetsLookup(
    $uuid,
    $body
);

// Extracting response status code
var_dump($apiResponse->getStatusCode());
// Extracting response headers
var_dump($apiResponse->getHeaders());

if ($apiResponse->isSuccess()) {
    echo 'AssetLookUpResult:';
    var_dump($apiResponse->getResult());
} else {
    $error = $apiResponse->getResult();
    var_dump($error);
}
```

## Errors

| HTTP Status Code | Error Description | Exception Class |
|  --- | --- | --- |
| 400 | Bad Request | [`BaseErrorModelException`](../../doc/models/base-error-model-exception.md) |
| 401 | Unauthorized | [`BaseErrorModelException`](../../doc/models/base-error-model-exception.md) |
| 422 | Unprocessable Content | [`BaseErrorModelException`](../../doc/models/base-error-model-exception.md) |
| 500 | Internal Server Error | [`BaseErrorModelException`](../../doc/models/base-error-model-exception.md) |


# Get Assets

Provides the user with a detailed listing of values associated with each asset included in the search string. The user will be able to search multiple assets using their Asset ID.

```php
function getAssets(string $uuid, string $assetIds): ApiResponse
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `uuid` | `string` | Header, Required | Unique request identifier |
| `assetIds` | `string` | Query, Required | semicolon separated asset id list<br><br>**Constraints**: *Maximum Length*: `2000` |

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `getResult()` method on this instance returns the response data which is of type [`Assets`](../../doc/models/assets.md).

## Example Usage

```php
$uuid = '2603dd4d-d3ea-400c-842c-71288cc2c412';

$assetIds = '12345;67890';

$assetInformationApi = $client->getAssetInformationApi();
$apiResponse = $assetInformationApi->getAssets(
    $uuid,
    $assetIds
);

// Extracting response status code
var_dump($apiResponse->getStatusCode());
// Extracting response headers
var_dump($apiResponse->getHeaders());

if ($apiResponse->isSuccess()) {
    echo 'Assets:';
    var_dump($apiResponse->getResult());
} else {
    $error = $apiResponse->getResult();
    var_dump($error);
}
```

## Errors

| HTTP Status Code | Error Description | Exception Class |
|  --- | --- | --- |
| 400 | Bad Request | [`BaseErrorModelException`](../../doc/models/base-error-model-exception.md) |
| 401 | Unauthorized | [`BaseErrorModelException`](../../doc/models/base-error-model-exception.md) |
| 422 | Unprocessable Content | [`BaseErrorModelException`](../../doc/models/base-error-model-exception.md) |
| 500 | Internal Server Error | [`BaseErrorModelException`](../../doc/models/base-error-model-exception.md) |

