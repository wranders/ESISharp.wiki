
## What is ESISharp?

In an effort to consolidate data access methods, CCP settled on the Eve Swagger Interface (ESI, pronounced 'Easy') to access both the static and fluid data that makes the Eve Online universe. 
**ESISharp** is a C# library for interacting with that powerful interface.


## How To Use

Include the ***ESISharp*** namespace and create one of the following objects:

* `ESIEve.Pulic()`
* <code>ESIEve.Authenticated( ***ClientID***, ***SecretKey*** )</code>
	* ***ClientID*** is <span style='color:red;'>required</span> for authenticated access.
	* ***SecretKey*** is optional, but will grant you a refresh token for future access.

> **Note:** `ESIEve.Authenticated()` has access to both Public and Authenticated paths, 
so there's no need to create multiple objects if you don't need to.

Requests are made with fluent-builder pattern.
Executing requests return the **EsiResponse** object.

### Request Examples

|||
|-|-|
| `ESIEve.Alliance.GetAll().Execute()` | Synchronous Request, returns **EsiResponse** |
| `ESIEve.Alliance.GetAll().ExecuteAsync()` | Asynchronous Request, returns **Task&lt;EsiResponse&gt;** |
| `ESIEve.Alliance.GetAll().Route("v1").Execute()` | Request a specific route/version |
| `ESIEve.Alliance.GetAll().DataSource(DataSource.Singularity).Execute()` | Request a specific DataSource (Server) |

> **Note:** Route and DataSource specifications can be used together and in any order.

### Response Structure

`EsiResponse` object structure:

| Parameter Name | Parameter Type |
|-|-|
| `Body` | String |
| `Code` | System.Net.HttpStatusCode |
| `Headers` | **EsiResponseHeaders** |

`EsiResponseHeaders` object structure:

| Parameter Name | Parameter Type | Description | 
|-|-|-|
| `ContentType` | String | Response body format |
| `Date` | DateTime | Time the request was made |
| `Expires` | DateTime | Time the request will be invalid |
| `LastModified` | DateTime | Time the request data was last modified by CCP |
| `Warning` | String | (Optional) Response warning message if one was returned 

## Requirements

* Json.NET

## Credits

EVE Online © 2017 [CCP hf.](https://www.ccpgames.com/)

## Contributors

[Mr. Nukealizer](https://github.com/MrNukealizer)