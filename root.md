# / (root)
| Content (Routes)  |
|:-----------------:|
| [Status](#status) |

***

## API-Status
### GET /status
Backend status is cached for about 90 seconds.

*Example Response:*
```JSON
{
  "api": "OK",
  "backend": {
    "SkinDB": "OK"
  }
}
```
> https://api.sprax2013.de/status