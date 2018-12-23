## installskin
### Usage
Called when installing an Installable Journal Skin with the Install button on the Deviation page. Loads Skin into "get_skins" of the Stash class, but it needs to be confirmed with needsAgree.
### Params
* int (i.e. "0")
* string (i.e. "journal")
* string (i.e. "")
* int (i.e. "402818542")

## allowed
### Usage
undocumented
### Params
* `user_id`: int (i.e. "15722926")

## needsAgree
### Usage
Called when agreeing to the terms of using a newly installed skin.
### Params
* `type`: int (i.e. 2 for "journal")
* `skinid: int

## acceptTerms
### Usage
Called when agreeing to the terms of using/editing a Journal Skin
### Params
* int
* int

Example: `["2","10152478"]`

## deleteskin
### Usage
Deletes a skin from the installed skins.
### Params
* `userid` : int (i.e. "15722926")
* `gruser_page` : string (i.e. "")
* `deviationid` : string (i.e. "13115528")

## loadskin
### Usage
When loading a skin. Returns skin CSS + Footer + Header
### Params
* `userid`: int
* `skinClass` : string (i.e. "journal")
* `skinid`: int

## saveskin
### Params
* `userid` : int
* string (i.e. "journal")
* `gruser_page` : string
* `skin` : object

## renameskin
### Params
* `userid` : int
* `skinClass` : string
* `gruser_page` : string
* `deviationid` : string
* `label` : string

## format
undocumented
### Params
* string
* string