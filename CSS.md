## installskin
### Usage
Called when installing an Installable Journal Skin with the Install button on the Deviation page. Loads Skin into "get_skins" of the Stash class, but it needs to be confirmed with needsAgree.
### Params
* int (i.e. "0")
* string (i.e. "journal")
* string (i.e. "")
* int (i.e. "402818542")

## allowed
### Params
* `id` : int (i.e. "15722926")

## needsAgree
### Usage
Called when agreeing to the terms of using a newly installed skin.
### Params
* int
* int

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
* int (i.e. "15722926")
* string (i.e. "")
* string (i.e. "13115528")

## loadskin
### Usage
When loading a skin. Returns skin CSS + Footer + Header
### Params
* `id`: int
* `type` : string (i.e. "journal")
* `id`: int

## saveskin
### Params
* int
* string
* string
* object

## renameskin
### Params
* int
* string
* string
* string
* string