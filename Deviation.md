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
Adds a deviation to an existing collection

### Usage
* When adding a deviation to a favourite folder

### Params
* `deviationid`: number
* `galleryid`: number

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

### Params
* `deviationid`: number
* `enablecomments`: boolean

### Response
Returns null on success.

## TogglePrints
### Params
Undocumented, but there are some

Example: `["629604259",false]`

## Unstore
Unstores a deviation, restoring public view.

### Params
* `deviationid`: number

### Response
Returns null on success.


## UpdateShareMode
Updates a deviation's share settings.

### Params
* `deviationid`: number
* `sharemode`: number (TODO: 0, 1, 2)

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

### Params
Undocumented, but there are some

Example: `["629604259","[]"]`

## UpdateCategoryId

### Params
Undocumented, but there are some

Example: `["629604259","1123"]

## UpdateDescription

### Usage
* When editing the description field of a deviation.

### Params
* `deviationid`: string (e.g. "571742073")
* `new_content`: string (e.g. "new description")

## UpdateTitle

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
* `deviationid`
* `assetid`

## add_attachment
undocumented

## Resize
undocumented

## save_gallery_destination
undocumented

## unsave_gallery_destination
undocumented

## save_group_destination
undocumented

## unsave_group_destination
undocumented

## get_madefire_pages
undocumented

### Params
* `deviationid`

## wantsComment
`REMOVED`

### Params
* id?

## UpdateKeywords
undocumented

## UpdateDownloadURL
undocumented

## UpdateLicenseType
undocumented

## UpdateRedrawDisplayAs
undocumented

## UpdatePremiumContentPrice
undocumented

## UpdatePremiumContentTerms
undocumented

## UpdateOauth2OriginalURLWhitelist
undocumented

## UpdateOauth2RedirectURIWhitelist
undocumented

## UpdateOauth2ClientType
Somewhere in the process of publishing/submitting an Application.

### Params
* `submission id?` (i.e. "643564432")
* `???` (i.e. "1")

## UpdateOauth2UserAgreementURL
undocumented

## UpdateOauth2UserAgreementTitle
undocumented

## TogglePremiumContent
undocumented

## ToggleDownloadable
undocumented

## ToggleWatermark
undocumented

## ToggleCritique
undocumented

## ToggleMature
undocumented

## ToggleJournalFeatured
undocumented

## toggle_excluded_from_scrapbook
undocumented

## DeleteFullview
undocumented

## RenotifyDevwatch
undocumented

## ToggleMatureOption
undocumented

## UpdatePrints
undocumented

## Publish
undocumented

## UpdateOriginalText
unocumented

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
