This method is used to create, remove and otherwise manipulate the user gallections (i.e. "gallery collections")

#### List of Collection types
Here's a list of known folder types:

| Name                               | Value | Constant                 |
| ---------------------------------- | ----: | :----------------------- |
| _undefined_                        |   `0` | MYSTERY                  |
| Deviation Page                     |   `1` | RESOURCE_DEVIATION       |
| User Gallery                       |  `20` | RESOURCE_GALLERIES       |
| Favourite Collections              |  `21` | RESOURCE_FAVCOLLECTIONS  |

For more resource types, refer to [[Resource Types]].


## create
Creates a new gallection folder.

**NOTE:** If a folder with the same name already exists, a number (e.g. **2**) is appended to the end of new folder name.

### Usage
* When adding a deviation to a new collection with the +favourite drop-down button

### Params
* `userid`: number
* `gallerytype`: number (e.g. 20 for Gallery and 21 for Favourites)
* `name`: string (e.g. "test dir")

### Response
On success, returns the new collection data, e.g.:
- `gallectionid`: number (e.g. 78397318)
- `name`: string (e.g. "test dir")
- `url`: string (e.g. `https://username.deviantart.com/favourites/78397318/test-dir`)

On error:
- `error`: "No gallections of the supplied resource type (<id>) are supported."
- `error`: "Not authorized"

## create_featured
Appears to create a "Featured" gallery for the current user if he doesn't have one already?

The actual purpose is kinda unknown. It seems to take the current user as a param, but you wouldn't be able to create galleries for other users. The second param appears to indicate a Favorites gallery.

See also [[Aggregations]].`get_galleries_initial` (both methods are typically called together)

### Usage
* I'm pretty sure I found this when initiating a drag-and-drop action.

### Params
* `deviantid` (?): number
* `gallerytype` (?): number (20 or 21)

### Response
Returns the new/existing gallery ID in `galleryid`. Used to also return a list of deviations, but that is apparently no more.

## get_gallections_info_by_username
`REMOVED` Appears to return the gallery id of each item in a users gallery.

### Params
* `deviantid`: number
* `gallerytype`: number (20 or 21)

### Response
Returns an array of `id`s for each item in a users gallery

## remove_resource
Removes a deviation from a gallery.

### Usage
* When removing a certain deviation for a favourite collection

### Params
* `userid`: number
* `gallerytype`: number (e.g. 20 for Gallery and 21 for Favourites)
* `galleryid`: number
* _unknown_: 1
* `deviationid`: number

### Response
undocumented

## add_resource

### Usage
* Drag-and-drop actions between folders.
* Copying deviations using the context menu.

### Params
* `userid`: number, the owner's userid
* `foldertype`: number (20 for Gallery, 21 for Favorites)
* `deviationid`: string (i.e. 42231485)
* `rid[0]`: number (1)
* `rid[1]`: number (i.e. 196838222) (TODO: retarded timestamp?)
* _???_: number (e.g. 0)

### Response
Return true on success.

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
Returns the list of gallections for a user.

### Usage
* When drag-n-dropping a deviation into a favourite folder in the slide menu

### Params
* `userid`: number

### Response
* On success, an array containing user gallections,
  e.g.: `[ {...}, {...}, {...} ]`.  
```json
    "galleryid": <id>,
    "type": 21,
    "position": 0,
    "parentid": null,
    "title": "Featured",
    "url": "https:\/\/www.deviantart.com\/<username>\/favourites\/<id>\/Featured",
    "approx_total": 143,
    "attributes": "0",
    "behavior": {
        "create_folder": true,
        "delete_folder": true,
        "edit_folder": true,
        "view_folder": true,
        "contribute_deviations": true,
        "recommend_deviations": true,
        "delete": true,
        "view": true,
        "log": true,
        "options_button": true,
        "arrange_folders": true,
        "edit_button": true,
        "blue_buttons": true,
        "drop_resources": true,
        "arrange_resources": true,
        "rename": true,
        "contribute": true,
        "recommend": true
    },
    "ids": [
        [1, <id>, 0],
        [1, <id>, 0],
        [1, <id>, 0]
    ],
    "top_resources": [
        [1, <id>, ". . . ."],
        [1, <id>, ". . . ."],
        [1, <id>, ". . . ."]
    ]
```

* On error:
    - `error`: "Not a valid user"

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

## save

### Usage
* Creates a new gallection (e.g. add a folder in your gallery or favourites.)

### Params
* `userid`: string
* `???`: string
* `???`: string (e.g.: "generic")
* `???`: object (e.g.: `{"set":"....."}`)

## delete

### Usage
* Removes a gallection (e.g. delete a folder in your gallery or favourites.)

### Params
* `userid`: string
* `foldertype`: number (20 for Gallery, 21 for Favorites)
* `folderid`: string

### Response
Returns null.

## reposition
undocumented

## get_gallections
This method returns a user's list of gallections (such as favourite folders).

### Usage
* Called when hovering the mouse on the add to favourite button of a deviation to display possible destination favourite folders.

### Params
* `userid`: number
* `foldertype`: number (e.g. `20` is for gallery and `21` is for favourites)

### Response
An array containing an object for each gallection.

    attributes: "0",
    gallectionid: "<id>",
    parentid: null,
    position: 0,
    title: "Featured"

## Gallections
undocumented

### Params
* string
* id
* id
* string

## oembed
undocumented

### Params
* string
* id
* id
* string
