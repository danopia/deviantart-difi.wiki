## installskin
Loads Skin into "get_skins" of the Stash class, but it needs to be confirmed with `needsAgree`.
### Usage
* Called when installing an Installable Journal Skin with the Install button on the Deviation page.
### Params
* int (i.e. "0")
* string (i.e. "journal")
* string (i.e. "")
* int (i.e. "402818542")

## allowed
Checks if the user is allowed to use journal skins (i.e. core members)
### Usage
* When opening the journal skins on either new journal or edit journal pages
### Params
* `userid`: int (i.e. "15722926")
### Response
If successful, returns the `user_id`.

If not allowed, fails with the following error:
- `error`: `[user_id]`

## needsAgree
### Usage
Called when agreeing to the terms of using a newly installed skin.
### Params
* `type`: int (e.g. 2 for "journal")
* `skinid: int
### Response
On success, _undocumented_

On fail:
    - `error`: "does not need agreement"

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
* `userid`: int (i.e. "15722926")
* `gruser_page`: string (i.e. "")
* `deviationid`: string (i.e. "13115528")

## loadskin
Returns an installed journal skin CSS + Footer + Header
### Usage
* When loading a skin into the journal skins editor
### Params
* `userid`: int (i.e. "15722926")
* `skinClass`: string (i.e. "journal")
* `skinid`: int
### Response
* `css`: contains the journal skin CSS
* `head`: the journal header
* `foot`: the journal footer
* `label`: the skin name (e.g. "Awesome Cool Skin")
* `itemid`: ???
* `authorid`: the `userid` of the skin designer
* `deviationid`: ??? (e.g. 0)
* `modified`: ??? (e.g. true)
* `meta`: 
    - 'SKIN_META_ATTRIBUTION': e.g. false
    - 'SKIN_META_MODIFIED': e.g. true
    - 'SKIN_META_FEATURED': e.g. false
    - 'SKIN_META_AGREED': e.g. true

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