# /SkinDB-Routes
This route is used by my [SkinDB](https://SkinDB.net/) project. You can access all of these routes by replacing `https://Api.Sprax2013.de/skindb/` with `https://Api.SkinDB.net/`. The use of the SkinDB.net domain is preferred but has no impact on performance as they both undergo the same server configuration.

|              Content (Routes)               |
|:-------------------------------------------:|
| [Provide a Skin](#provide-a-skin)           |
| [Provide-Status](#provide-status)           |
| [Skin](#skin)                               |
| [Skins (List)](#skins-list)                 |
| [Skins (Random)](#skins-random)             |
| [Skin Metadata (get)](#skin-metadata-get)   |
| [Skin Metadata (set)](#skin-metadata-set)   |
| [Search Skin](#search-skin)                 |
| [Statistics](#statistics)                   |

***

## Provide a Skin
### GET /skindb/provide
| Query-Parameter | Description      |
|:---------------:|------------------|
| data            | UUID or Skin-URL |

The host of a Skin-URL must be included in the whitelist. A non-whitelisted URL is accepted but fails afterwards. (A manual review is required to be whitelisted)

**Please set the *User-Agent*  header to a custom one (publicly visible)!**

*Example Response:*
```JSON
{
  "ID": 24550,
  "SkinData": "http://textures.minecraft.net/texture/cba19660f2128f81f29fb38ab9ad958f9b6a5ebe583bb7ce3c5ab948e5d23603",
  "SkinID": null,
  "UserAgent": "Sprax2013 (SkinDB-ACP)",
  "Status": null
}
```
> https://api.skindb.net/provide?data=http://textures.minecraft.net/texture/cba19660f2128f81f29fb38ab9ad958f9b6a5ebe583bb7ce3c5ab948e5d23603 **(Please URL-Encode the value of the *data* parameter)**

## Provide-Status
### GET /skindb/provide/:id
| Parameter | Description                                  |
|:---------:|----------------------------------------------|
| :id       | The ID that you got when you provided a skin |

Possible pending statuses:
* `0` Unknown Error
* `1` Success
* `2` Duplicate
* `3` Invalid Data
* `4` Wrong Dimensions
* `5` Non-Whitelisted URL

*Example Response:*
```JSON
{
  "ID": 24550,
  "SkinData": "http://textures.minecraft.net/texture/cba19660f2128f81f29fb38ab9ad958f9b6a5ebe583bb7ce3c5ab948e5d23603",
  "SkinID": 24550,
  "UserAgent": "Sprax2013 (SkinDB-ACP)",
  "Status": 1
}
```
> https://api.skindb.net/provide/24550

## Skin
### GET /skindb/skin/:id
| Parameter | Description |
|:---------:|-------------|
| :id       | The SkinID  |

*Example Response:*
```JSON
{
  "id": 24550,
  "Skin": {
    "cleanHash": "cba19660f2128f81f29fb38ab9ad958f9b6a5ebe583bb7ce3c5ab948e5d23603",
    "overlay": true,
    "steveArms": true
  },
  "urls": {
    "mojang": "http://textures.minecraft.net/texture/cba19660f2128f81f29fb38ab9ad958f9b6a5ebe583bb7ce3c5ab948e5d23603",
    "clean": "https://assets.skindb.net/skins/24550/skin.png",
    "original": "https://assets.skindb.net/skins/24550/original.png",
    "render": "https://api.mineskin.org/render/skin?url=https://assets.skindb.net/skins/24550/skin.png"
  }
}
```
> https://api.skindb.net/skin/24550

## Skins (List)
### GET /skindb/skin/list
| Query-Parameter | Description                                                                                |
|:---------------:|--------------------------------------------------------------------------------------------|
| count           | Size of the list (Default: `25`, Max: `50`)                                                |
| page            | The page to show (Default: `1`)                                                            |
| sortDESC        | Sorts the list de- or ascending. Possible Values: `true`, `false`, `1`, `0` (Default: `1`) |

*Example Response:*
```JSON
[
  {
    "id": 24550,
    "Skin": {
      "cleanHash": "cba19660f2128f81f29fb38ab9ad958f9b6a5ebe583bb7ce3c5ab948e5d23603",
      "overlay": true,
      "steveArms": true
    },
    "urls": {
      "mojang": "http://textures.minecraft.net/texture/cba19660f2128f81f29fb38ab9ad958f9b6a5ebe583bb7ce3c5ab948e5d23603",
      "clean": "https://assets.skindb.net/skins/24550/skin.png",
      "original": "https://assets.skindb.net/skins/24550/original.png",
      "render": "https://api.mineskin.org/render/skin?url=https://assets.skindb.net/skins/24550/skin.png"
    }
  }
]
```
> https://api.skindb.net/skin/list?count=1

## Skins (Random)
### GET /skindb/skin/list
| Query-Parameter | Description                                |
|:---------------:|--------------------------------------------|
| count           | Size of the list (Default: `1`, Max: `50`) |

*Example Response:*
```JSON
[
  {
    "id": 22014,
    "Skin": {
      "cleanHash": "287ed41228c1c918febf02ae9bd5885a3ff0b0c5bd97b996abf5b5b612e773f1",
      "overlay": true,
      "steveArms": true
    },
    "urls": {
      "mojang": "http://textures.minecraft.net/texture/287ed41228c1c918febf02ae9bd5885a3ff0b0c5bd97b996abf5b5b612e773f1",
      "clean": "https://assets.skindb.net/skins/22014/skin.png",
      "original": "https://assets.skindb.net/skins/22014/original.png",
      "render": "https://api.mineskin.org/render/skin?url=https://assets.skindb.net/skins/22014/skin.png"
    }
  }
]
```
> https://api.skindb.net/skin/random

## Skin Metadata (get)
### GET /skindb/skin/:id/meta
| Parameter | Description |
|:---------:|-------------|
| :id       | The SkinID  |

Possible sex (biological):
* `0` None (e.g. animal)
* `1` Female
* `2` Male

Possible ages:
* `0` Normal
* `1` Senior Citizen

Possible hair length:
* `0` Normal
* `1` Long

*Example Response:*
```JSON
{
  "ID": 59,
  "CharacterName": "Mario",
  "CharacterURL": "https://en.wikipedia.org/wiki/Mario",
  "SkinOriginName": null,
  "SkinOriginURL": null,
  "Sex": 2,
  "Age": 0,
  "WearsMask": false,
  "MaskCharacterName": null,
  "MaskCharacterURL": null,
  "WearsHat": false,
  "HatType": null,
  "HairLength": 0,
  "Job": "Plumber,hero",
  "Accessories": null,
  "MiscTags": "nintendo,red,mustache"
}
```
> https://api.skindb.net/skin/5/meta

## Skin Metadata (set)
### POST /skindb/skin/:id/meta
***Protected***: This route requires authentication with an API token

| Parameter | Description |
|:---------:|-------------|
| :id       | The SkinID  |

The request body has to have the exact layout as its GET-Request.

## Search Skin
### GET /skindb/search
| Query-Parameter | Description                     |
|:---------------:|---------------------------------|
| q               | The search query                |
| page            | The page to list (Default: `1`) |

*Example Response:*
```JSON
[
  {
    "id": 22014,
    "Skin": {
      "cleanHash": "287ed41228c1c918febf02ae9bd5885a3ff0b0c5bd97b996abf5b5b612e773f1",
      "overlay": true,
      "steveArms": true
    },
    "urls": {
      "mojang": "http://textures.minecraft.net/texture/287ed41228c1c918febf02ae9bd5885a3ff0b0c5bd97b996abf5b5b612e773f1",
      "clean": "https://assets.skindb.net/skins/22014/skin.png",
      "original": "https://assets.skindb.net/skins/22014/original.png",
      "render": "https://api.mineskin.org/render/skin?url=https://assets.skindb.net/skins/22014/skin.png"
    }
  }
]
```
> https://api.skindb.net/search?q=male

## Statistics
### GET /skindb/stats
| Query-Parameter | Description                                              |
|:---------------:|----------------------------------------------------------|
| deep            | Lists the User-Agents that provided skins (Default: `0`) |

*Example Response:*
```JSON
{
  "estSkinCount": 24320,
  "duplicateSkinCount": 194,
  "pendingCount": 0,
  "lastUpdate": 1556653636112
}
```
> https://api.skindb.net/stats