# Asset Request

```php
$assetRequestApi = $client->getAssetRequestApi();
```

## Class Name

`AssetRequestApi`

## Methods

* [Update Asset Request](../../doc/controllers/asset-request.md#update-asset-request)
* [Create Asset Request](../../doc/controllers/asset-request.md#create-asset-request)
* [Delete Asset Request](../../doc/controllers/asset-request.md#delete-asset-request)
* [Get Asset Request](../../doc/controllers/asset-request.md#get-asset-request)


# Update Asset Request

For an asset request that has successfully posted through the Asset Request API, the user will be able to update any field of the asset request.

```php
function updateAssetRequest(string $uuid, ?AssetUpdateRequest $body = null): ApiResponse
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `uuid` | `string` | Header, Required | Unique request identifier |
| `body` | [`?AssetUpdateRequest`](../../doc/models/asset-update-request.md) | Body, Optional | Asset request input |

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `getResult()` method on this instance returns the response data which is of type [`AssetRequestResult`](../../doc/models/asset-request-result.md).

## Example Usage

```php
$uuid = '60bd550c-3fea-4465-aa92-457c616e0bc8';

$body = AssetUpdateRequestBuilder::init(
    12345
)
    ->issuerName('1-800 Contacts')
    ->facilityName('Term Loan A')
    ->cusIpNumber('123AB45C')
    ->linNumber('123AB45C')
    ->loanXid('123AB45C')
    ->globalCommitment(10000000)
    ->spreadType('LIBOR')
    ->spread(0.14)
    ->maturityDate(DateTimeHelper::fromSimpleDate('2025-05-22'))
    ->marketTradeType('PRI')
    ->privateFacility(false)
    ->comments('This is a test.')
    ->priority('Normal')
    ->build();

$assetRequestApi = $client->getAssetRequestApi();
$apiResponse = $assetRequestApi->updateAssetRequest(
    $uuid,
    $body
);

// Extracting response status code
var_dump($apiResponse->getStatusCode());
// Extracting response headers
var_dump($apiResponse->getHeaders());

if ($apiResponse->isSuccess()) {
    echo 'AssetRequestResult:';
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


# Create Asset Request

Based on user supplied values a new asset request will be submitted. When successful a request ID will be returned to provide the user with the ability to search for the status or to delete the asset request.

```php
function createAssetRequest(string $uuid, ?AssetRequestInput $body = null): ApiResponse
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `uuid` | `string` | Header, Required | Unique request identifier |
| `body` | [`?AssetRequestInput`](../../doc/models/asset-request-input.md) | Body, Optional | Asset request input |

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `getResult()` method on this instance returns the response data which is of type [`AssetRequestResult`](../../doc/models/asset-request-result.md).

## Example Usage

```php
$uuid = 'b576d4f6-0deb-4b40-b9dd-16178216cbbd';

$body = AssetRequestInputBuilder::init()
    ->issuerName('1-800 Contacts')
    ->facilityName('Term Loan A')
    ->cusIpNumber('123AB45C')
    ->linNumber('123AB45C')
    ->loanXid('123AB45C')
    ->globalCommitment(10000000)
    ->spreadType('LIBOR')
    ->spread(0.14)
    ->maturityDate(DateTimeHelper::fromSimpleDate('2025-05-22'))
    ->marketTradeType('PRI')
    ->privateFacility(false)
    ->comments('This is a test.')
    ->priority('Normal')
    ->build();

$assetRequestApi = $client->getAssetRequestApi();
$apiResponse = $assetRequestApi->createAssetRequest(
    $uuid,
    $body
);

// Extracting response status code
var_dump($apiResponse->getStatusCode());
// Extracting response headers
var_dump($apiResponse->getHeaders());

if ($apiResponse->isSuccess()) {
    echo 'AssetRequestResult:';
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


# Delete Asset Request

The user will have the ability to cancel (delete) a new asset request. The user will be restricted to only those asset requests submitted by their organization.

```php
function deleteAssetRequest(string $uuid, ?AssetDeleteRequest $body = null): ApiResponse
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `uuid` | `string` | Header, Required | Unique request identifier |
| `body` | [`?AssetDeleteRequest`](../../doc/models/asset-delete-request.md) | Body, Optional | asset request for deletion |

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `getResult()` method on this instance returns the response data which is of type [`AssetRequestResult`](../../doc/models/asset-request-result.md).

## Example Usage

```php
$uuid = 'fbf5094c-accf-4fe1-b7da-4ce29a950c7d';

$body = AssetDeleteRequestBuilder::init(
    12345
)
    ->comments('This is a test.')
    ->build();

$assetRequestApi = $client->getAssetRequestApi();
$apiResponse = $assetRequestApi->deleteAssetRequest(
    $uuid,
    $body
);

// Extracting response status code
var_dump($apiResponse->getStatusCode());
// Extracting response headers
var_dump($apiResponse->getHeaders());

if ($apiResponse->isSuccess()) {
    echo 'AssetRequestResult:';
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


# Get Asset Request

For an asset request that has successfully posted, the user will be able to retrieve the current status of that asset. This will allow the user to follow the steps of the asset request process.

```php
function getAssetRequest(string $uuid, int $requestId): ApiResponse
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `uuid` | `string` | Header, Required | Unique request identifier |
| `requestId` | `int` | Template, Required | requestId<br><br>**Constraints**: `>= 1`, `<= 2147483647` |

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `getResult()` method on this instance returns the response data which is of type [`AssetRequestStatus`](../../doc/models/asset-request-status.md).

## Example Usage

```php
$uuid = 'e5a5532d-2479-46d2-bf99-e5f44022d922';

$requestId = 12345;

$assetRequestApi = $client->getAssetRequestApi();
$apiResponse = $assetRequestApi->getAssetRequest(
    $uuid,
    $requestId
);

// Extracting response status code
var_dump($apiResponse->getStatusCode());
// Extracting response headers
var_dump($apiResponse->getHeaders());

if ($apiResponse->isSuccess()) {
    echo 'AssetRequestStatus:';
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

