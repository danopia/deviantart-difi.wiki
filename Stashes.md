More information about this class can be obtained by studying the [`stash.js`](https://web.archive.org/web/20181222071054/https://s.deviantart.net/css/stash.js) and [`stash.page.js`](https://web.archive.org/web/20181222071735/https://s.deviantart.net/css/stash.page.js) file.

## delete_deviation_from_stashes

### Usage
* When clicking "Delete" on a deviation in the Sta.sh

### Params
* `deviationid`: string (e.g. "640985910")

### Response
Returns null.

## get_root_stream
Returns list of draft deviations in Sta.sh?

### Params
* `offset`: string (e.g. "0" or "5")
* `limit`: string (e.g. "15", "120" or "360")
* `filter`: string (e.g. "writer_sidebar", "" or null)

Examples: `["0","0",null]`, `["0","15","writer_sidebar"]`, ["5","360",""]

## get_folder_as_stack_thumbs
undocumented

### Params
* `stashid`: string (e.g. "6566674588052091")
* `traversal_offset`: string (e.g. "" or "25")

## move_into
undocumented

### Params
* `absorbing_stack`: string (e.g. "8736158813794610")
* `injecting_stack`: string (e.g. "3496505973744672")

## get_folder_id
undocumented

### Params
* unknown: string, for example "Drafts"

## remove_from_named_stack
undocumented

### Params
* unknown
* unknown: string, e.g. "Drafts"

## set_description
undocumented

### Params
* `current_folderid`
* `name`

## get_description
undocumented

### Params
* `current_folderid`: string (e.g. "7371145541314968")

### Response
* `formatted`: null
* `raw`: null

## rename
undocumented

### Params
* `current_folderid`
* `name`

## merge
undocumented

### Params
* `surviving_id`
* `stashid`

## set_position

### Params
* `surviving_id`
* `position`

## get_folder_stream
Returns list of draft deviations in a Sta.sh folder?

### Params
* `current_folderid`: string (e.g. "7371145541314968")
* `offset`: string (e.g. "0")
* `limit`: string (e.g. "0")
* `filter`: string (e.g. "")
* `browselimit`: string (e.g. "120")

### Response
* `datex`: string (contains long html string)
* `id`: number (e.g. 7371145541314968)
* `name`: string (e.g. "Drafts" or "Folder Name")
* `offset`: number (e.g. "0")
* `owner_avatar`: string (e.g. "https://a.deviantart.net/avatars/d/a/dadroid-bot.png?2")
* `ownerid`: string (e.g. "37591934")

## move_to_parent_stack
undocumented

### Params
* `stashid`
