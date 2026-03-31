
# Get Barcodes Response Error Exception

Get Barcodes Response – Contains the list of active barcodes for a specific account.

*This model accepts additional fields of type object.*

## Structure

`GetBarcodesResponseErrorException`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `ECash` | [`List<BarcodeDetails>`](../../doc/models/barcode-details.md) | Optional | The list of active barcodes associated with the account. |
| `ResponseDetails` | [`List<ResponseDetail>`](../../doc/models/response-detail.md) | Optional | Required: A list of response details providing status codes, descriptions, and additional information about the result of the operation. |
| `AdditionalProperties` | `object this[string key]` | Optional | - |

## Example (as JSON)

```json
{
  "eCash": [
    {
      "partnerId": "partnerId4",
      "partnerName": "partnerName8",
      "programCode": "programCode6",
      "productCode": "productCode8",
      "accountIdentifier": "accountIdentifier8"
    },
    {
      "partnerId": "partnerId4",
      "partnerName": "partnerName8",
      "programCode": "programCode6",
      "productCode": "productCode8",
      "accountIdentifier": "accountIdentifier8"
    },
    {
      "partnerId": "partnerId4",
      "partnerName": "partnerName8",
      "programCode": "programCode6",
      "productCode": "productCode8",
      "accountIdentifier": "accountIdentifier8"
    }
  ],
  "responseDetails": [
    {
      "code": 38,
      "subCode": 96,
      "description": "description0",
      "url": "url4"
    }
  ],
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

