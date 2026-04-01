
# Custom Header Signature



Documentation for accessing and setting credentials for Bearer.

## Auth Credentials

| Name | Type | Description | Setter | Getter |
|  --- | --- | --- | --- | --- |
| Authorization | `string` | Please insert JWT with Bearer into field | `authorization` | `getAuthorization()` |



**Note:** Auth credentials can be set using `BearerCredentialsBuilder::init()` in `bearerCredentials` method in the client builder and accessed through `getBearerCredentials` method in the client instance.

## Usage Example

### Client Initialization

You must provide credentials in the client as shown in the following code snippet.

```php
use AssetMasterServicesAssetsLib\Authentication\BearerCredentialsBuilder;
use AssetMasterServicesAssetsLib\AssetMasterServicesAssetsClientBuilder;

$client = AssetMasterServicesAssetsClientBuilder::init()
    ->bearerCredentials(
        BearerCredentialsBuilder::init(
            'Authorization'
        )
    )
    ->build();
```


