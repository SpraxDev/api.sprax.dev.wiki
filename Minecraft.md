# /mc-Routes
The following routes cache the Mojang API response to 'bypass' Mojang's rate limits (Obviously it will not be bypassed, but you will not accidentally hit the limit [e.g. BungeeCord setup]). For example, if a route is restricted to one request per minute, the cached version is still available for 60 seconds.

For a more detailed explanation of the Mojang API, see <https://wiki.vg/Mojang_API>.

## Rate Limiting
Currently no rate limiting but keep in mind that lookups by username are deprecated and uuids should be used instead. If there are too many requests by username, rate limiting may be introduced afterwards.

***

|                       Content (Routes)                           |
|:----------------------------------------------------------------:|
| [Username → UUID](#username--uuid)                               |
| [Username/UUID → Profile](#usernameuuid--profile)                |
| [Username/UUID → Name History](#usernameuuid--name-history)      |
| [Username/UUID → Skin](#usernameuuid--skin)                      |
| [Username/UUID → Rendered Skin](#usernameuuid--rendered-skin)    |
| [Username/UUID → Cape](#usernameuuid--cape)                      |
| ~~[Blocked Servers](#blocked-servers)~~                          |
|                                                                  |
|             [***Custom Routes***](#custom-routes)                |
| ~~[Known Blocked Servers](#known-blocked-servers)~~              |
| ~~[Check a host (Blocked Servers)](#check-a-host-blocked-servers)~~  |

***

## Username → UUID
### GET /mc/uuid/:username
| Parameter | Description                        |
|:---------:|------------------------------------|
| :username | The username you want the uuid for |

| Query-Parameter | Description                                                 |
|:---------------:|-------------------------------------------------------------|
| at (optional)   | A timestamp to retrieve the UUID at a specifc time (passed milliseconds since _midnight, January 1, 1970 UTC_) |

*Example Response:*
```JSON
{
  "id": "407b28ede7bd451693d93361fecb7889",
  "name": "Sprax2013"
}
```
> https://api.sprax2013.de/mc/uuid/Sprax2013

## Username/UUID → Profile
### GET /mc/profile/:user
| Parameter | Description                                                                           |
|:---------:|---------------------------------------------------------------------------------------|
| :user     | The name or UUID (with or without hyphens) for which you want to retrieve the profile |

| Query-Parameter | Description                                                                                     |
|:---------------:|-------------------------------------------------------------------------------------------------|
| raw (optional)  | Extracts some additional information (Possible values: `true`, `false`, `0`, `1` - Default: `0`) |

If `raw` is `1` or `true` the response looks like it came directly from Mojang. Otherwise the following fields are added: `id_hyphens` (like `id` but with hyphens), `legacy` (`true` or `false`, maybe `null` if unknown), `textures` object (contains: `skinURL` (string or `null`), `capeURL` (string or `null`), `texture_value`, `texture_signature`), `name_history` (array of current and past names)

*Example Responses:*
```JSON
{
  "id": "407b28ede7bd451693d93361fecb7889",
  "name": "Sprax2013",
  "properties": [
    {
      "name": "textures",
      "value": "<Base64 string>",
      "signature": "<Base64 string; signed data using Yggdrasil's private key>"
    }
  ]
}
```
> https://api.sprax2013.de/mc/profile/407b28ede7bd451693d93361fecb7889

```JSON
{
  "id": "407b28ede7bd451693d93361fecb7889",
  "id_hyphens": "407b28ed-e7bd-4516-93d9-3361fecb7889",
  "name": "Sprax2013",
  "legacy": false,
  "textures": {
    "skinURL": "http://textures.minecraft.net/texture/67f69b2160872ad214544c94041d9d233e679fd1bab0d18fe1b38f1b91190ae",
    "capeURL": null,
    "texture_value": "<Base64 string>",
    "texture_signature": "<Base64 string; signed data using Yggdrasil's private key>"
  },
  "name_history": [
    {
      "name": "Sprax2013"
    }
  ]
}
```
> https://api.sprax2013.de/mc/profile/407b28ede7bd451693d93361fecb7889?raw=false

## Username/UUID → Name History
### GET /mc/history/:user
| Parameter | Description                                                                           |
|:---------:|---------------------------------------------------------------------------------------|
| :user     | The name or UUID (with or without hyphens) for which you want to retrieve the profile |

*Example Response:*
```JSON
[
  {
    "name": "Sprax2013"
  }
]
```
> https://api.sprax2013.de/mc/history/407b28ede7bd451693d93361fecb7889

## Username/UUID → Skin
### GET /mc/skin/:user
Retrieves a skin for a specific player and clean it up beforehand. If not disbled, skins are upgraded to 1.8 (64x64 pixels) format and areas not used by the vanilla client are removed (set transparent).

| Parameter | Description                                                                           |
|:---------:|---------------------------------------------------------------------------------------|
| :user     | The name or UUID (with or without hyphens) for which you want to retrieve the profile |

| Query-Parameter     | Description                                                                           |
|:-------------------:|---------------------------------------------------------------------------------------|
| download (optional) | Automatically start the download instead of showing the image (`true` or `false`, Default: `false`) |
| raw (optional) | Don't clean and upgrade the skin (send it, as it came directly from Mojang) (`true` or `false`, Default: `false`) |
| url (optional) | Get's a skin by URL instead of Username/UUID. `:user` has to be set to `x-url` |

*Examples:*
> https://api.sprax2013.de/mc/skin/407b28ede7bd451693d93361fecb7889

> https://api.sprax2013.de/mc/skin/407b28ede7bd451693d93361fecb7889?download=true

> https://api.sprax2013.de/mc/skin/x-url?url=https://textures.minecraft.net/texture/545c0a41f5a9cbb95a2d5f989557147c3dae03235b0ca5c0c9e6bf00c985bcfd (consider [url encoding](https://www.urlencoder.org/) the url

## Username/UUID → Rendered Skin
### GET /mc/skin/:user/:skinArea
Retrieves a skin for a specific player and clean it up beforehand. If not disbled, skins are upgraded to 1.8 (64x64 pixels) format and areas not used by the vanilla client are removed (set transparent).

| Parameter | Description                                                                           |
|:---------:|---------------------------------------------------------------------------------------|
| :user     | The name or UUID (with or without hyphens) for which you want to retrieve the profile |
| :skinArea | One of the following: `head`, `bust`, `body` |

| Query-Parameter     | Description                                                                           |
|:-------------------:|---------------------------------------------------------------------------------------|
| download (optional) | Automatically start the download instead of showing the image (`true` or `false`, Default: `false`) |
| size (optional) | The resulting image size in pixels (Default: `512`) |
| slim (optional) | Override the used model to render (3px or 4px arms) (`true` or `false`) |
| overlay (optional) | Should the overlay skin parts be rendered (`true` or `false`, Default: `true`) |
| url (optional) | Get's a rendered skin by URL instead of Username/UUID. `:user` has to be set to `x-url` |

*Examples:*
> https://api.sprax2013.de/mc/skin/407b28ede7bd451693d93361fecb7889/bust

> https://api.sprax2013.de/mc/skin/407b28ede7bd451693d93361fecb7889/body?overlay=false

> https://api.sprax2013.de/mc/skin/x-url/head?url=https://textures.minecraft.net/texture/545c0a41f5a9cbb95a2d5f989557147c3dae03235b0ca5c0c9e6bf00c985bcfd (consider [url encoding](https://www.urlencoder.org/) the url

## Username/UUID → Cape
### GET /mc/capes/:capeType/:user
Retrieves a skin for a specific player and clean it up beforehand. If not disbled, skins are upgraded to 1.8 (64x64 pixels) format and areas not used by the vanilla client are removed (set transparent).

| Parameter | Description                                                                           |
|:---------:|---------------------------------------------------------------------------------------|
| :user     | The name or UUID (with or without hyphens) for which you want to retrieve the profile |
| :capeType | One of the following: `Mojang`, `OptiFine`, `Laby_Mod` |

| Query-Parameter     | Description                                                                           |
|:-------------------:|---------------------------------------------------------------------------------------|
| download (optional) | Automatically start the download instead of showing the image (`true` or `false`, Default: `false`) |

*Examples:*
> https://api.sprax2013.de/mc/capes/mojang/61699b2ed3274a019f1e0ea8c3f06bc6

> https://api.sprax2013.de/mc/capes/optifine/407b28ede7bd451693d93361fecb7889

> https://api.sprax2013.de/mc/capes/laby_mod/069a79f444e94726a5befca90e38aaf5

<!--
## Blocked Servers
### GET /mojang/blockedservers

*This route is cached for 15 minutes.*

*Example Response:*
```JSON
[
  "26b07aaec4373bec32872fdb416959fa6d33a58a",
  "72fd29f430c91c583bb7216fe673191dc25a7e18",
  "e38e82a54b47c7c5394670bb34b3aa941219959b"
]
```
> https://api.sprax2013.de/mojang/blockedservers

# Custom Routes
These routes are not from Mojang, but from me.

## Known Blocked Servers
*This route is cached for 15 minutes.*

### GET /mojang/blockedservers/known
| Query-Parameter | Description                                                                                     |
|:---------------:|-------------------------------------------------------------------------------------------------|
| listHosts       | Should the known hosts been listed? (Possible values: `true`, `false`, `0`, `1` - Default: `1`) |

I have a large database for collecting and hashing hosts. Thanks to this database, I can reverse engineer all hosts.
Unlike other services known to me, it is possible to get all the hosts and the exact number of known ones.

*Example Response:*
```JSON
{
  "blockedServers": 2260,
  "known": 2110,
  "database": 30258192,
  "hosts": [
    "*.24sucht.net",
    "*.360spinning.com",
    "<And many more>"
  ]
}
```
> https://api.sprax2013.de/mojang/blockedservers/known?listHosts=1

## Check a host (Blocked Servers)
### GET /mojang/blockedservers/check
| Query-Parameter | Description                            |
|:---------------:|----------------------------------------|
| host            | The host to check for (Domain or IPv4) |

I have a large database for collecting and hashing hosts. Thanks to this database, I can reverse engineer all hosts.
Unlike other services known to me, it is possible to get all the hosts and the exact number of known ones.

*Example Response:*
```JSON
{
  "*.cherrybread.net": false,
  "cherrybread.net": false,
  "*.net": false
}
```
> https://api.sprax2013.de/mojang/blockedservers/check?host=CherryBread.net
-->