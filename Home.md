# Api.Sprax2013.de

This API is publicly hosted on [Api.Sprax2013.de](https://Api.Sprax2013.de/).
The API uses its own cache and that of [CloudFlare](https://www.cloudflare.com/). For the best performance, you should pay attention to the expiry headers.

[[/HEMS|HEMS]]

## Routes
| Route               | Description                                                                            |
|:-------------------:|----------------------------------------------------------------------------------------|
| [[/ (root)\|Root]]  | Things related to this API, e.g. its status                                            |
| [[/Mojang\|Mojang]] | Like the original Mojang-API (for Minecraft) but with a cache to prevent rate limiting |
| [[/SkinDB\|SkinDB]] | The API used for [SkinDB.net](https://SkinDB.net/)                                     |
| [[/HEMS\|HEMS]]     | This route is for my school projects and could be poorly documented.                   |

## General Information
This API always sends and receives JSON formatted bodies, unless specified. If your request was blocked by [CloudFlare](https://www.cloudflare.com/), you're likely to get HTML instead of JSON.

### Errors
The API makes use of [HTTP Status Codes](https://en.wikipedia.org/wiki/List_of_HTTP_status_codes). You can get detailed information from the response body.

**Example:**
```JSON
{
  "status": 400,
  "msg": "The parameter 'User' is invalid"
}
```
> https://api.sprax2013.de/mojang/profile/:user

## Rate Limiting
This API currently is not rate limited but is protected by [CloudFlare](https://www.cloudflare.com/) that may block your request.