More information about this class can be obtained by studying the following files:

* [`stash.js`](https://web.archive.org/web/20181222074017/https://s.deviantart.net/css/stash.js)
* [`stashwriter.js`](https://web.archive.org/web/20181222075100/https://s.deviantart.net/css/stashwriter.js)

## Favourite
`REMOVED` – This call seems to have been removed and not used anymore.

Adds the indicated deviation to the user's favorites, or removes it if already favorited. Toggles; if the Deviation is already faved, it unfaves it.

### Usage
* Used when favoriting or unfavoriting deviations using the deviation's page.

### Params
* `deviationid`: id of the deviation to be (+/-)faved.

### Response
Returns a string that can be shown to the user.

    "Favourite added"
    "Favourite removed"

## add_favourite
Similar to 'Favourite', but is used exclusively to add the indicated deviation to the user's favorites.

### Usage
* Used when favoriting deviations using the deviation's page.

### Params
* `deviationid`: number

### Response
If successful, returns a string that can be shown to the user.

    "Favourite added"

If the request is a failure, returns an error message similar to:

    "Error adding/removing favourite: Trackback: #errno"

Whereas #errorno is a negative number indicating the error codes;
Known values with probable causes are:

    -3: deviation does not exist or can not be accessed.
    -7: deviation is already in a favourite list.

## add_favourite_to_folder
Adds a deviation to an existing favourite collection

### Usage
* When adding a deviation to a favourite folder

### Params
* `deviationid`: number, the deviation id
* `folderid`: string, (i.e. the `galleryid` of an existing favourite folder)

### Response
If successful, returns a string that can be shown to the user.

    "Favourite added"

If the request is a failure, returns an error message similar to:

    "Deviation can not be favourited."

## remove_favourite
Similar to 'Favourite', but is used exclusively to remove the indicated deviation from the user's favorites.

### Usage
* Used when removing deviations from the favourites.

### Params
* `deviationid`: number

### Response
If successful, returns a string that can be shown to the user.

    "Favourite removed"


## IsFavourite
`REMOVED` – This call seems to have been removed and not used anymore.  
For alternative methods to fetch the favourite status, visit [this page](../Fetching-Favourite-status).

Determines whether or not a deviation is favorited.

### Params
* `deviationid`: number

### Response
Returns "1" if favorited, "0" otherwise.

## CheckCrosswatch
`REMOVED` Used to check if you have +faved several deviations from an artist. If you had, it was used to create a modal asking you if you would like to watch that artist.

### Params
* `username`: string (e.g. `spyed`)

### Response
undocumented

## Store
Stores a deviation, temporarily hiding it from the public.

### Params
* `deviationid`: number

### Response
Returns null on success.


## ToggleComments
Enables or disables comments for a deviation.

### Usage
* When editing a Deviation using the inline editor

### Params
* `deviationid`: number
* `enablecomments`: boolean

### Response
Returns null on success.

On error:
    - `error`: "You must be the deviation owner to toggle the comment preference"

## TogglePrints
Enables or disables the "Sell Prints" option in a Deviation

### Usage
* When editing a Deviation using the inline editor

### Params
* `deviationid`: number (e.g. 629604259)
* `enableprints`: boolean (e.g. false)

### Response
* On success, _null_.
* On fail:
    - `error`: "You must be the deviation owner to toggle the prints preference"

## Unstore
Unstores a deviation, restoring public view.

### Params
* `deviationid`: number

### Response
Returns null on success.


## UpdateShareMode
Updates a deviation's share settings.

### Usage
* When editing a Deviation using the inline editor

### Params
* `deviationid`: number
* `sharemode`: number (**0**: _TODO_, **1**: Show share buttons, **2**: Hide share buttons, **3**: Hide & require login to view)

### Response
Returns null on success.



## DeleteSingle
Used to delete a deviation.

### Usage
* When clicking on the Delete button on a user's deviation

### Params
* `deviationid`: id of the deviation to be deleted
* `reasonid`: an integer corresponding to a reason for deleting the Deviation (e.g. 0)

Possible `reasonid`s are:

    0: Unspecified
    1: Updating with newer revision
    2: No longer desired
    4: Cleaning up deviation submissions
    5: Leaving DeviantArt

Historically, the "Cleaning up deviation submissions" reason was assigned with id **3** instead of **4**.

### Response
* On success, _null_.
* On fail:
    - `error`: "You must be the deviation owner to DeleteSingle"

## GetOriginalText

### Usage
Called when accessing the Deviation's description in the "Edit Skin" box.

### Params
* `deviation_id`: int (e.g. "777859200")

### Response
```json
"id": 777859200,
"text": "This is an example text",
"title": "Devious Journal Draft",
"version": "0",
"stash": true,
"privateid": "8926736330769491",
"url": "https:\/\/sta.sh\/02fw9i21u6ab",
"short_url": "https:\/\/sta.sh\/02fw9i21u6ab",
"metadata": {
    "skinid": "11780738",
    "flip": 0,
    "song": "",
    "book": "",
    "movie": "",
    "food": "",
    "drink": "",
    "game": "",
    "fullview": false
},
"skin": {
    "userid": "27200967",
    "itemid": "11780738",
    "itemtype": "2",
    "deviationid": "245948517",
    "attributes": "8",
    "label": "Rainbow Journal Skin v.1.3"
}
```

## UpdateTags
Changes a Deviation's tags - more research needed

### Usage
* When saving a Deviation in the edit page

### Params
* `deviation_id`: int (e.g. 629604259)
* `tags`: string containing json-encoded array
```json
[
    ["tag1", "typed"],
    ["tag2", "typed"],
    ["etc", "typed"],
]
```

## UpdateContestId
Changes a Deviation's Contest Id?

### Usage
* When saving a Deviation in the edit page

### Params
* `deviation_id`: int (e.g. 629604259)
* `contest_id`: number (e.g. "0" for no contest?)

## UpdateCategoryId
Assigns a Deviation with a category

### Usage
* When saving a Deviation in the edit page

### Params
* `deviation_id`: int (e.g. 629604259)
* `cat_id`: number (e.g. "1123")

**TODO:** How is cat_id calculated?

## UpdateDescription

### Usage
* When editing the description field of a deviation.

### Params
* `deviationid`: string (e.g. "571742073")
* `new_content`: string, accepts html (e.g. "new description")

### Response
* On success:
    - `original`: string, contains the new description
    - `description`: string, contains the new description
* On error:
    - `error`: You must be the Deviation owner to update the description

## UpdateTitle
Changes a Deviation's title

### Usage
* When editing the title field of a deviation.

### Params
* `deviationid`: string (e.g. "571742073")
* `name`: string (e.g. "My really nice art")

## deviationids_from_stashids
undocumented

## delete_attachment
undocumented

### Params
* `deviationid`: int
* `assetid`

## add_attachment
undocumented

### Params
* `deviationid`: int
* `attachment_id`: int

## Resize
undocumented

### Usage
* When editing a Deviation using the inline editor

### Params
* `deviation_id`: number
* `value`: ???

## save_gallery_destination
undocumented

### Usage
* When editing a Deviation using the inline editor

### Params
* `deviationid`: number
* `value`: ???

## unsave_gallery_destination
undocumented

### Usage
* When editing a Deviation using the inline editor

### Params
* `deviationid`: number
* `value`: ???

## save_group_destination
undocumented

### Usage
* When editing a Deviation using the inline editor

### Params
* `deviation_id`: number
* `group_id`: number (e.g. "0")
* `gallery_id`: ???

## unsave_group_destination
undocumented

### Usage
* When editing a Deviation using the inline editor

### Params
* `deviationid`: number
* `value`: ???

## get_madefire_pages
undocumented

### Params
* `deviationid`

## wantsComment
Purpose unknown

### Params
* id?

## UpdateKeywords
undocumented

### Usage
* When editing a Deviation using the inline editor

### Params
* `deviationid`: number
* `value`: ???

## UpdateDownloadURL
undocumented

### Usage
* When editing a Deviation using the inline editor

### Params
* `deviationid`: number
* `value`: ???

## UpdateLicenseType
Changes a Deviation's license

### Usage
* When editing a Deviation using the inline editor

### Params
* `deviation_id`: int
* `license_type`: string (e.g. "by", "by-sa", "by-nd", "by-nc", "by-nc-sa", "by-nc-nd")
    - **Creative Commons** enables `by`
    - **Allow modifications** controls `sa` (share-alike) and `nd`
    - **Allow commercial uses** disabled will result in `nc`

## UpdateRedrawDisplayAs
undocumented

### Usage
* When editing a Deviation using the inline editor

### Params
* `deviationid`: number
* `value`: ???

## UpdatePremiumContentPrice
undocumented

### Usage
* When editing a Deviation using the inline editor

### Params
* `deviationid`: number
* `value`: ???

## UpdatePremiumContentTerms
undocumented

### Usage
* When editing a Deviation using the inline editor

### Params
* `deviationid`: number
* `value`: ???

## UpdateOauth2OriginalURLWhitelist
undocumented

### Usage
* When editing a Deviation using the inline editor

### Params
* `deviationid`: number
* `value`: ???

## UpdateOauth2RedirectURIWhitelist
undocumented

### Usage
* When editing a Deviation using the inline editor

### Params
* `deviationid`: number
* `value`: ???

## UpdateOauth2ClientType
Somewhere in the process of publishing/submitting an Application.

### Usage
* When editing a Deviation using the inline editor

### Params
* `submission id?` (i.e. "643564432")
* `???` (i.e. "1")

## UpdateOauth2UserAgreementURL
undocumented

### Usage
* When editing a Deviation using the inline editor

### Params
* `deviationid`: number
* `value`: ???

## UpdateOauth2UserAgreementTitle
undocumented

### Usage
* When editing a Deviation using the inline editor

### Params
* `deviationid`: number
* `value`: ???

## ToggleScraps
undocumented

### Usage
* When editing a Deviation using the inline editor

### Params
* `deviationid`: number
* `value`: ???

## TogglePremiumContent
undocumented

### Usage
* When editing a Deviation using the inline editor

### Params
* `deviationid`: number
* `value`: ???

## ToggleDownloadable
undocumented

### Usage
* When editing a Deviation using the inline editor

### Params
* `deviationid`: number
* `value`: ???

## ToggleWatermark
undocumented

### Usage
* When editing a Deviation using the inline editor

### Params
* `deviationid`: number
* `value`: ???

## ToggleCritique
undocumented

### Usage
* When editing a Deviation using the inline editor

### Params
* `deviationid`: number
* `value`: ???

## ToggleMature
Marks a Deviation as "Mature Content".

### Usage
* When selecting "Yes" or "No" on the Deviation edit page

### Params
* `deviationid`: int (e.g. 780240862)
* `is_mature`: boolean (e.g. `true` for mature content)

### Response
* On success, returns null.
* On error:
    - `error`: "You must be the deviation owner to update the mature preferences"

## ToggleMatureLocked
Marks a Deviation as "Mature Content" permanently?

**TODO:** What's the difference?

### Usage
Purpose unknown

### Params
* `deviationid`: int (e.g. 780240862)
* `is_mature`: boolean (e.g. `true` for mature content)

### Response
* On success, returns null.
* On error:
    - `error`: "You must be the deviation owner to update the mature preferences"

## save_subject_tags
undocumented

### Params
* `deviationid`: int (e.g. 780240862)
* `value`: string (e.g. `[]`)
* `uses_autosave`: boolean (e.g. true)

### Response
undocumented

## ToggleJournalFeatured
undocumented

### Usage
* When editing a Deviation using the inline editor

### Params
* `deviationid`: number
* `value`: ???

## toggle_excluded_from_scrapbook
undocumented

### Usage
* When editing a Deviation using the inline editor

### Params
* `deviationid`: number
* `value`: ???

## DeleteFullview
undocumented

## Usage
Purpose unknown

### Params
* `deviationid`: number

## RenotifyDevwatch
When this method is called, the owner's watchers will be notified of the Deviation update.

The message center (i.e. notifications) of the watchers will display the Deviation with an "(updated)" message beneath the title.

### Usage
* On the Deviation edit page when "Notify your watchers" is checked

### Params
* `deviation_id`: number (e.g. 780240862)

### Response
* On success, returns _null_
* On error:
    - `error`: "You must be the deviation owner to update the original file"

## ToggleMatureOption
undocumented

### Usage
* When editing a Deviation using the inline editor

### Params
* `deviation_id`: number
* `option`: ???
* `toggle`: ???

## UpdatePrints
undocumented

## Publish
undocumented

## UpdateOriginalText
unocumented

### Usage
* When editing a Deviation using the inline editor

### Params
* `deviationid`: number
* `value`: ???

## oembed
undocumented

### Params
* string
* id
* id
* string

## get_paid_download_link
undocumented

### Params
* `deviationid`

## rate_assets
undocumented

### Params
* `deviationid`
* `rating?`

## RequestPrint
`REMOVED` Used to send a request to the artist asking that they make the Deviation available for purchase as a print.

### Params
* `deviationid`

## reload_meta_pane
`REMOVED`

### Params
* `deviationid`
