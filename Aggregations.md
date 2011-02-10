## add_resource
Adds a deviation to a gallery.

### Usage
* Drag-and-drop actions between folders.
* Copying or moving deviations using the context menu.

### Params
* `userid`: string
* `???`: number/string (observed `0` and `"326330479"`) (TODO: might be the deviation to place this one before)
* `gallerytype`: number (21 for Favorites)
* `deviationid`: number (i.e. 42787550)
* `???`: number (1) *NOTE* This was observed only when the second param had a non-zero value. Otherwise this param is omitted.
* `timestamp` (?): number (i.e. 196838222)
  * This timestamp appears to be of the gallery creation.
  * It seems like the second digit has been removed, i.e. 19*2*6838222 => 196838222. I'm not sure why, and it seems like this would rollover, like, in five weeks. I'm guessing this because it points back 6 days, which is probable for gallery creation, with the 2 added.
* `???`: number (0)

### Response
Return true on success.


## get_galleries_initial
Returns an array of galleries that belong to a user. Assumed to work for any user, but only tested on the current user. Also tells you what you can do to each gallery and a list of a few deviations in the gallery, for the purpose of showing the gallery to the user.

### Usage
  * "Collect" menu
  * Drag-n-drop to add to Favorites

### Params
  * `userid`: string
  * `gallerytype`: number (21 for Favorites)
  * `???`: number (1)

### Response
Returns an array of galleries. Example gallery structure:

    {"galleryid":42231485,
     "type":21,
     "position":0,
     "parentid":null,
     "title":"Featured",
     "approx_total":42,
     "pageid":null,
     "attributes":0,
     "behavior":{
       "create_folder":true,
       "delete_folder":true,
       "edit_folder":true,
       "view_folder":true,
       "contribute_deviations":true,
       "recommend_deviations":true,
       "delete":true,
       "view":true,
       "log":true,
       "options_button":true,
       "arrange_folders":true,
       "edit_button":true,
       "blue_buttons":true,
       "drop_resources":true,
       "arrange_resources":true,
       "rename":true,
       "contribute":true,
       "recommend":true},
     "ids":[
       [1,196390464,0], [1,196469601,0], [1,102922651,0]],
     "top_resources":[
       [1,196390464,"<div class=\"tt-aa\"  collect_rid=\"1:196390464\" usericon=http:\/\/a.deviantart.net\/avatars\/c\/
        i\/cinderrainfall.jpg?9> . . . <\/div>"],
       [1,196469601, . . . ],
       [1,102922651, . . . ]]}


## remove_resource
Removes a deviation from a gallery.

### Usage
* Drag-and-drop actions between folders.
* Moving deviations using the context menu.

### Params
* `userid`: string
* `gallerytype`: string (21 for Favorites)
* `deviationid`: string (i.e. 42231485)
* `???`: number (1)
* `timestamp` (?): number (i.e. 196838222)
  * This timestamp appears to be of the gallery creation.
  * It seems like the second digit has been removed, i.e. 19*2*6838222 => 196838222. I'm not sure why, and it seems like this would rollover, like, in five weeks. I'm guessing this because it points back 6 days, which is probable for gallery creation, with the 2 added.

### Response
Return true on success.