## create
undocumented

## create_featured
Appears to create a "Featured" gallery for the current user if he doesn't have one already? The actual purpose is kinda unknown. It seems to take the current user as a param, but you wouldn't be able to create galleries for other users. The second param appears to indicate a Favorites gallery.

See also [[Aggregations]].`get_galleries_initial` (both methods are typically called together)

### Usage
* I'm pretty sure I found this when initiating a drag-and-drop action.

### Params
* `deviantid` (?): number
* `gallerytype` (?): number (20 or 21)

### Response
Returns the new/existing gallery ID in `galleryid`. Used to also return a list of deviations, but that is apparently no more.

## get_gallections_info_by_username
`Removed`: Appears to return the gallery id of each item in a users gallery.

### Params
* `deviantid`: number
* `gallerytype`: number (20 or 21)

### Response
Returns an array of `id`s for each item in a users gallery

## remove_resource
Removes a deviation from a gallery.

## add_resource

## move_resource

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

## get_gallections_with_permissions

### Usage
When moving Faves from one folder to another and clicking on "Move to", probably returns a list of all collections you can move them into.

### Params
* id
* id
* nullable_uint

## rename
undocumented
### Params
* `userid`
* `typeid`
* `setid`
* `name`
## get_collections_for_lub
* id

## toggle_watch
### Usage
When watching a collection.
### Params
* `???` i.e. "11555439"
* `???` i.e. "21"
* `collectionid` i.e. "50016531"
* boolean (true means watch, false means unwatch)


## move_under
undocumented

## delete
undocumented

## reposition
undocumented

## get_gallections
undocumented
### Params
* id
* id

## Gallections
undocumented
### Params
* string
* id
* id
* string

## ## oembed
undocumented
### Params
* string
* id
* id
* string