This class is used to manage Journal Skins.

More information about this class can be found by analyzing the [`journal-editor.js`](https://web.archive.org/web/20181223085845/https://s.deviantart.net/css/journal-editor.js) file.

## installskin
Loads Skin into "get_skins" of the Stash class, but it needs to be confirmed with `needsAgree`.
### Usage
* Called when installing an Installable Journal Skin with the Install button on the Deviation page.
### Params
* int (e.g. "0")
* string (e.g. "journal")
* string (e.g. "")
* int (e.g. "402818542")

## allowed
Checks if the user is allowed to use journal skins (i.e. core members)
### Usage
* When opening the journal skins on either new journal or edit journal pages
### Params
* `userid`: int (e.g. "15722926")
### Response
If successful, returns the `user_id`.

If not allowed, fails with the following error:
- `error`: `[user_id]`

## needsAgree
### Usage
Called when agreeing to the terms of using a newly installed skin.
### Params
* `type`: int (e.g. 2 for "journal")
* `skinid: int (e.g. "10152478")
### Response
On success, _undocumented_

On fail:
    - `error`: "does not need agreement"

## acceptTerms
### Usage
Called when agreeing to the terms of using/editing a Journal Skin
### Params
* `type`: int (e.g. 2 for "journal")
* `skinid: int (e.g. "10152478")
### Response
On success, _undocumented_

On fail:
    - `error`: "Unable to agree to terms"

## deleteskin
### Usage
Deletes a skin from the installed skins.
### Params
* `userid`: int (e.g. "15722926")
* `gruser_page`: string (e.g. "blog" for `is_group_skin`, or "" if none)
* `deviationid`: string (e.g. "13115528")

## loadskin
Returns an installed journal skin CSS + Footer + Header
### Usage
* When loading a skin into the journal skins editor
### Params
* `userid`: int (e.g. "15722926")
* `skinClass`: string (e.g. "journal")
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
### Usage
* Saves a new journal skin
* Saves changes to a journal skin
### Params
* `userid`: int
* `skinClass`: string (e.g. "journal")
* `gruser_page`: string (e.g. "blog" for `is_group_skin`, or "" if none)
* `skin`: object
    - `css`: contains the journal skin CSS
    - `head`: the journal header
    - `foot`: the journal footer
    - `label`: the skin name (e.g. "Awesome Cool Skin")
    - `itemid`: ???
    - `authorid`: int (e.g. "15722926")
    - `is_group_skin`: boolean

If `itemid` is equal to `-1`, a new skin is created, otherwise it returns the edited skin's id.

## renameskin
### Params
* `userid`: int
* `skinClass`: string
* `gruser_page`: string
* `deviationid`: string
* `label`: string

## format
Purpose unknown
### Params
* string
* string
