## create_featured
Appears to create a "Featured" gallery for the current user if he doesn't have one already? The actual purpose is kinda unknown. It seems to take the current user as a param, but you wouldn't be able to create galleries for other users. The second param appears to indicate a Favorites gallery.

See also [[Aggregations]].`get_galleries_initial` (both methods are typically called together)

### Usage
* I'm pretty sure I found this when initiating a drag-and-drop action.

### Params
* `deviantid` (?): number
* `gallerytype` (?): number (21)

### Response
Names the gallery and appears to return a complete list of deviation IDs that are in it. (TODO: up to how many?)

    {"galleryid":42231485,
     "approx_total":42,
     "ids":[
       ["1","196390464",null],
       ["1","196469601",null],
       . . .]}


## remove_resource
Removes a deviation from a gallery.

### Usage
* Drag-and-drop actions between folders.
* Moving deviations using the context menu.

### Params
* `userid`: string
* `foldertype`: number (20 for Gallery, 21 for Favorites)
* `deviationid`: string (i.e. 42231485)
* `???`: number (1)
* `???`: number (i.e. 196838222) (TODO: retarded timestamp?)

### Response
Return true on success.