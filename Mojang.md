# /Mojang-Routes
The following routes cache the Mojang API response to 'bypass' Mojang's rate limits (Obviously it will not be bypassed, but you will not accidentally hit the limit [e.g. BungeeCord setup]). For example, if a route is restricted to one request per minute, the cached version is valid for 62 seconds.

For a more detailed explanation of the Mojang API, see <https://wiki.vg/Mojang_API>.

|                       Content (Routes)                           |
|:----------------------------------------------------------------:|
| [Username → UUID](#username---uuid)                              |
| [User → Profile](#user---profile)                                |
| [User → Name History](#user---name-history)                      |
| [User → Skin](#user---skin)                                      |
| [User → Skin  (File)](#user---skin-file)                         |
| [Blocked Servers](#blocked-servers)                              |
|                                                                  |
|             [***Custom Routes***](#custom-routes)                |
| [Known Blocked Servers](#known-blocked-servers)                  |
| [Check a host (Blocked Servers)](#check-a-host-blocked-servers)  |

***

## Username -> UUID
### GET /mojang/uuid/:username/:at?
| Parameter      | Description                                                 |
|:--------------:|-------------------------------------------------------------|
| :username      | The name for which you want to get the UUID                 |
| :at (optional) | A timestamp to retrieve the UUID at the specified timestamp |

*Example Response:*
```JSON
{
  "id": "407b28ede7bd451693d93361fecb7889",
  "name": "Sprax2013"
}
```
> https://api.sprax2013.de/mojang/uuid/Sprax2013

## User -> Profile
### GET /mojang/profile/:user
| Parameter | Description                                                                           |
|:---------:|---------------------------------------------------------------------------------------|
| :user     | The name or UUID (with or without hyphens) for which you want to retrieve the profile |

*Example Response:*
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
> https://api.sprax2013.de/mojang/profile/407b28ed-e7bd-4516-93d9-3361fecb7889

## User -> Name history
### GET /mojang/history/:user
| Parameter | Description                                                                           |
|:---------:|---------------------------------------------------------------------------------------|
| :user     | The name or UUID (with or without hyphens) for which you want to retrieve the profile |

*Example Response:*
```JSON
[
  {
    "name": "RelaxCraft"
  },
  {
    "name": "byAlpha",
    "changedToAt": 1517839516000
  },
  {
    "name": "JNSAPH",
    "changedToAt": 1526566258000
  }
]
```
> https://api.sprax2013.de/mojang/history/15b7285c8fcc460887c50e03a9bd8a10

## User -> Skin
### GET /mojang/skin/:user
| Parameter | Description                                                                           |
|:---------:|---------------------------------------------------------------------------------------|
| :user     | The name or UUID (with or without hyphens) for which you want to retrieve the profile |

*Example Response:*
```JSON
{
  "url": "http://textures.minecraft.net/texture/a76e9ed560865b515a6de28ec55abaed61ed4c8ed8ba9eb952551406abd4b97",
  "slim": true
}
```
> https://api.sprax2013.de/mojang/skin/407b28ed-e7bd-4516-93d9-3361fecb7889

## User -> Skin (File)
### GET /mojang/skinfile/:user
| Parameter | Description                                                                           |
|:---------:|---------------------------------------------------------------------------------------|
| :user     | The name or UUID (with or without hyphens) for which you want to retrieve the profile |

*Example Response:*

![Example Response for /mojang/skinfile/:user](https://api.sprax2013.de/mojang/skinfile/407b28ed-e7bd-4516-93d9-3361fecb7889)

> https://api.sprax2013.de/mojang/skinfile/407b28ed-e7bd-4516-93d9-3361fecb7889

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