# Api.Sprax2013.de

This API is publicly hosted on [Api.Sprax2013.de](https://Api.Sprax2013.de/).
The API uses its own cache **and** [CloudFlare](https://www.cloudflare.com/). For the best performance, you should pay attention to the expiry headers.

## Routes
| Route               | Description                                                                            |
|:-------------------:|----------------------------------------------------------------------------------------|
| [[/mc\|Minecraft]] | Like the original Mojang-API (for Minecraft) but with a cache to prevent rate limiting and more |
| ~~[[/SkinDB\|SkinDB]]~~ | ~~The API used for [SkinDB.net](https://SkinDB.net/)~~ **Outdated** |
| | |
| [[/status\|Status]]  | The api's status (not cached) |

## General Information
This API always sends and receives JSON formatted bodies, unless specified. If your request was blocked by [CloudFlare](https://www.cloudflare.com/) (non 200 status code), you're likely to get HTML instead of JSON.

### Errors
Errors reported by the API currently consist of two parts: [HTTP Status Code](https://en.wikipedia.org/wiki/List_of_HTTP_status_codes) and an JSON-Body

**Example:**
```JSON
{
  "error": "Bad Request",
  "message": "Missing or invalid url parameters",
  "details": [
    {
      "param": "user",
      "condition": "user.length > 0"
    }
  ]
}
```
> https://api.sprax2013.de/mc/profile/

* `error` always is a string, _normally_ containing an explanaition of the HTTP Status Code.
* `message` tries to explain what is wrong
* `details` (not always there) gives a more detailed explanation on how to fix this error

## Rate Limiting
This API in generall is not rate limited. **Please make sure to take a look on the other wiki pages for further information for this.**

The API is protected by [CloudFlare](https://www.cloudflare.com/), to block bad behaving clients.
If you are having trouble, don't hesitate to open an [issue](https://github.com/Sprax2013/Api.Sprax2013.de/issues).