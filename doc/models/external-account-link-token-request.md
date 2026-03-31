
# External Account Link Token Request

Represents a request to generate a link token for connecting an external bank account using a third-party provider (e.g., Plaid, Finicity).
Contains all necessary information to initiate the external account linking process, including account reference, device type, provider type, customer identifier, and additional options.
Used to securely obtain a link token that enables the user to authenticate and authorize access to their external bank account for ACH or other funding operations.
Inherits standard request metadata from Gd.Bos.DataTransfer.Request.RequestBase.

## Structure

`ExternalAccountLinkTokenRequest`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `AccountReferenceId` | `string` | Optional | The internal reference ID for the Green Dot account to which the external account will be linked.<br>This property is not serialized in the request payload. |
| `DeviceType` | [`DeviceType2?`](../../doc/models/device-type-2.md) | Optional | The type of device initiating the link token request (e.g., Web, IOS, Android). |
| `Options` | `Dictionary<string, string>` | Optional | Optional. A dictionary of additional options or parameters to customize the link token request. |
| `Externalaccountprovider` | [`Externalaccountprovider2?`](../../doc/models/externalaccountprovider-2.md) | Optional | The external account provider type (e.g., Plaid, Finicity) used to generate the link token. |
| `CustomerId` | `string` | Optional | The unique identifier of the customer requesting the link token. |

## Example (as JSON)

```json
{
  "AccountReferenceId": "AccountReferenceId8",
  "deviceType": "Unknown",
  "options": {
    "key0": "options3",
    "key1": "options2"
  },
  "externalaccountprovider": 0,
  "customerId": "customerId4"
}
```

