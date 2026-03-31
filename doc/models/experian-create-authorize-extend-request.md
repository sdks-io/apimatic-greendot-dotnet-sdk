
# Experian Create Authorize Extend Request

Represents a request to create or extend an authorization with Experian.
Contains all required parameters for the authorization process, including headers, URIs, and context-specific values.
Inherits from Gd.Bos.DataTransfer.Request.RequestBase to provide standard request metadata and header details.

## Structure

`ExperianCreateAuthorizeExtendRequest`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `AuthorizationGss` | `string` | Optional | Gets or sets the authorization header value for GSS authentication. |
| `RedirectUri` | `string` | Optional | Gets or sets the redirect URI to be used after authorization. |
| `ResponseType` | `string` | Optional | Gets or sets the response type for the authorization request. |
| `Audience` | `string` | Optional | Gets or sets the audience for the authorization request. |
| `Resource` | `string` | Optional | Gets or sets the resource for which authorization is requested. |
| `Subject` | `string` | Optional | Gets or sets the subject of the authorization request. |
| `Brand` | `string` | Optional | Gets or sets the brand associated with the authorization request. |
| `Scope` | `string` | Optional | Gets or sets the scope of the authorization request. |
| `State` | `string` | Optional | Gets or sets the state parameter for the authorization request, used for correlation and validation. |

## Example (as JSON)

```json
{
  "authorization_Gss": "authorization_Gss8",
  "redirect_uri": "redirect_uri8",
  "response_type": "response_type8",
  "audience": "audience6",
  "resource": "resource0"
}
```

