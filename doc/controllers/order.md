# Order

```csharp
OrderApi orderApi = client.OrderApi;
```

## Class Name

`OrderApi`

## Methods

* [Post Order Request](../../doc/controllers/order.md#post-order-request)
* [Get Order](../../doc/controllers/order.md#get-order)


# Post Order Request

This API is used to get inventory order information from partners.

******


***Http Status Code***

<table><thead><tr><th>Name</th><th>Comment</th></tr></thead><tbody><tr><td>200</td><td>success</td></tr><tr><td>400</td><td>bad request, like unsupported operation</td></tr><tr><td>401</td><td>Unauthorized</td></tr></tbody></table>
******


***Inventory Management***

<table><thead><tr><th>Group</th><th>Property</th><th>Required</th><th>Constraint/Scenario</th><th>HttpStatus</th><th>Code</th><th>Sub Code</th><th>Description</th></tr></thead><tbody><tr><td></td><td>clientReferenceNumber</td><td>Y</td><td>&gt;= 2 characters and &lt;= 40 characters</td><td>400</td><td>400</td><td>Required: 6021,Invalid: 6022</td><td>Unique string sent by partner to identify the request</td></tr><tr><td></td><td>email</td><td>Y</td><td>if provided valid email with max 255 char</td><td>400</td><td>400</td><td>6003</td><td></td></tr><tr><td></td><td>phone</td><td>Y</td><td>if provided, 10 digits</td><td>400</td><td>1040</td><td>6004</td><td></td></tr><tr><td></td><td>company</td><td>N</td><td>If provided, &gt;= 2 characters and &lt;= 40 characters</td><td>400</td><td>400</td><td>6030</td><td></td></tr><tr><td></td><td>companyId</td><td>N</td><td>Is Required if company is provided, &gt;= 2 characters and &lt;= 40 characters</td><td>400</td><td>400</td><td>6031</td><td></td></tr><tr><td></td><td>deliveryType</td><td>Y</td><td></td><td>400</td><td>600</td><td>Required: 6001,Invalid: 6002</td><td>Options: Reg, Onn, Pse, Rush</td></tr><tr><td>lines</td><td>lineType</td><td>Y</td><td>Must be "Plastic"</td><td>400</td><td>600</td><td>Required: 6041,Invalid: 6042</td><td>Options: Plastic, Blank</td></tr><tr><td></td><td>productCode</td><td>Y</td><td>Must be Ceridian GPR product code</td><td>400</td><td>1000</td><td>Required: 6051, Invalid: 6052</td><td>Invalid product code for program</td></tr><tr><td></td><td>inventoryCode</td><td>Y</td><td>&gt;=2 and &lt;=40</td><td>400</td><td>6000</td><td>Required: 6061,Invalid: 6062</td><td></td></tr><tr><td></td><td>quantity</td><td>Y</td><td>&gt;=10 and &lt;=10000</td><td>400</td><td>400</td><td>Required: 6081, Invalid: 6082</td><td></td></tr><tr><td>deliveryAddress</td><td>contactName</td><td>Y</td><td>&gt;= 2 characters and &lt;=35 characters</td><td>400</td><td>400</td><td>Required: 6101,Invalid: 6102</td><td>Contact receiving the shipment</td></tr><tr><td></td><td>addressLine1</td><td>Y</td><td>&gt;= 2 characters and &lt;= 30 characters</td><td>400</td><td>400</td><td>Required: 6111,Invalid: 6112</td><td></td></tr><tr><td></td><td>addressLine2</td><td>N</td><td>&lt;= 30 characters</td><td>400</td><td>400</td><td>6121</td><td></td></tr><tr><td></td><td>city</td><td>Y</td><td>&lt;= 25 characters</td><td>400</td><td>400</td><td>Required: 6131, Invalid: 6132</td><td></td></tr><tr><td></td><td>state</td><td>Y</td><td>Must be two characters</td><td>400</td><td>400</td><td>Required: 6141, Invalid: 6142</td><td></td></tr><tr><td></td><td>postalCode</td><td>Y</td><td>Must be 5 digits only</td><td>400</td><td>400</td><td>Required: 6151, Invalid: 6152</td><td></td></tr><tr><td></td><td>country</td><td>Y</td><td>Must be 3 characters</td><td>400</td><td>600</td><td>Required: 6161, Invalid: 6162</td><td>must be USA</td></tr><tr><td></td><td>residential</td><td>Y</td><td>Must be 1 character</td><td>400</td><td>600</td><td>Required: 6171, Invalid: 6172</td><td>Must be Y or N</td></tr></tbody></table>


```csharp
PostOrderRequestAsync(
    string programCode,
    string xGdRequestId,
    Models.PostOrderRequest body = null)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `programCode` | `string` | Template, Required | The program code associated with the inventory order. |
| `xGdRequestId` | `string` | Header, Required | The unique request identifier provided in the X-GD-RequestId header for tracking. |
| `body` | [`PostOrderRequest`](../../doc/models/post-order-request.md) | Body, Optional | The order request payload containing order details, delivery address, and contact information. |

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `Data` property of this instance returns the response data which is of type [Models.PostOrderResponse](../../doc/models/post-order-response.md).

## Example Usage

```csharp
string programCode = "programCode0";
string xGdRequestId = "X-GD-RequestId8";
PostOrderRequest body = new PostOrderRequest
{
    ClientReferenceNumber = "clientReferenceNumber0",
    Lines = new List<Line>
    {
        new Line
        {
            LineType = "lineType2",
            ProductCode = "productCode8",
            InventoryCode = "inventoryCode4",
            Quantity = 116,
        },
    },
    DeliveryAddress = new DeliveryAddress
    {
        ContactName = "contactName0",
        AddressLine1 = "addressLine12",
        AddressLine2 = "addressLine24",
        City = "city4",
        State = "state8",
        PostalCode = "postalCode2",
        Country = "country0",
    },
    DeliveryType = "deliveryType4",
    Phone = "phone4",
    Company = "company4",
    CompanyId = "companyId6",
    Email = "email0",
};

try
{
    ApiResponse<PostOrderResponse> result = await orderApi.PostOrderRequestAsync(
        programCode,
        xGdRequestId,
        body
    );
}
catch (ApiException e)
{
    Console.WriteLine(e.Message);
    if (e is PostOrderResponseErrorException)
    {
       // TODO: Handle PostOrderResponseErrorException exception here
    }
}
```

## Errors

| HTTP Status Code | Error Description | Exception Class |
|  --- | --- | --- |
| 400 | Bad Request | [`PostOrderResponseErrorException`](../../doc/models/post-order-response-error-exception.md) |
| 401 | Unauthorized | `ApiException` |
| 403 | Forbidden | [`PostOrderResponseErrorException`](../../doc/models/post-order-response-error-exception.md) |
| 500 | Internal Server Error | [`PostOrderResponseErrorException`](../../doc/models/post-order-response-error-exception.md) |
| 503 | Service Unavailable | [`PostOrderResponseErrorException`](../../doc/models/post-order-response-error-exception.md) |


# Get Order

This API is used to get inventory order information from partners.

******


***Http Status Code***

<table><thead><tr><th>Name</th><th>Comment</th></tr></thead><tbody><tr><td>200</td><td>success</td></tr><tr><td>400</td><td>bad request, like unsupported operation</td></tr><tr><td>401</td><td>Unauthorized</td></tr></tbody></table>


```csharp
GetOrderAsync(
    string xGdRequestId,
    string programCode,
    string orderIdentifier)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `xGdRequestId` | `string` | Header, Required | The unique request identifier provided in the X-GD-RequestId header for tracking and correlation. |
| `programCode` | `string` | Template, Required | The program code associated with the inventory order. |
| `orderIdentifier` | `string` | Template, Required | The unique identifier of the order whose status is being queried. |

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `Data` property of this instance returns the response data which is of type [Models.GetOrderResponse](../../doc/models/get-order-response.md).

## Example Usage

```csharp
string xGdRequestId = "X-GD-RequestId8";
string programCode = "programCode0";
string orderIdentifier = "orderIdentifier8";
try
{
    ApiResponse<GetOrderResponse> result = await orderApi.GetOrderAsync(
        xGdRequestId,
        programCode,
        orderIdentifier
    );
}
catch (ApiException e)
{
    Console.WriteLine(e.Message);
    if (e is GetOrderResponseErrorException)
    {
       // TODO: Handle GetOrderResponseErrorException exception here
    }
}
```

## Errors

| HTTP Status Code | Error Description | Exception Class |
|  --- | --- | --- |
| 400 | Bad Request | [`GetOrderResponseErrorException`](../../doc/models/get-order-response-error-exception.md) |
| 401 | Unauthorized | `ApiException` |
| 403 | Forbidden | [`GetOrderResponseErrorException`](../../doc/models/get-order-response-error-exception.md) |
| 500 | Internal Server Error | [`GetOrderResponseErrorException`](../../doc/models/get-order-response-error-exception.md) |
| 503 | Service Unavailable | [`GetOrderResponseErrorException`](../../doc/models/get-order-response-error-exception.md) |

