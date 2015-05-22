##General Information:
* Most calls inside the GrusersModules require Post Messages
* the userid can be fetched by dA's html code 
    * using code-injection: `var id=deviantART.deviant.id`
    * using userscript's unsafeWindow: `var id=unsafeWindow.deviantART.deviant.id`
    * parsing dA's html code matching: `if (!window.deviantART) deviantART = {};deviantART.deviant ={"loggedIn":true,"browseShadows":true,"username":"Dediggefedde","symbol":"=","usericon":35,"id":**3396247**,"`

## addModuleCommit
Commits the modules, saving the changes for future visitors.

### Usage
* Called when closing the modules modal dialog.

### Params
* `userid`: string (i.e. "160230")
* `pageid` (?): string (i.e. "324391")
* `moduleid` (?): string (i.e. "344422741")

### Response
Returns `null` on success.


## displayModule
Fetches the HTML to display a module.

### Usage
* Used when a module is loaded after the page, i.e. when a module is only shown when expanded from a menubar item.

### Params
* `pageid`: string (i.e. "16020530")
* `moduleid` (?): string (i.e. "324398324")
* `module` (?): string (i.e. "stats_pageviews" or "generic")
* `???`: array (i.e. {offset: "10"} or [])

### Response
Returns a classic [[Dialog]], with the additional fields "frame_behavior" and "has_errors". Basic framework:

    {"html":" . . . ",
     "frame_behavior":
      {"log":true,
       "delete":true,
       "edit":true,
       "edit_view":"config"},
     "has_errors":false,
     "css":"",
     "dwaitcalls":[],
     "pageData":[],
     "deps":[],
     "title":null}

**Note**: `"delete":true` is only present if it is true.


## findAndDisplayModule

### Params
* `pageid`: number (i.e. 16020530)
* `???`: string ("hidden")
* `module`: string ("submit_to_groups")
* `view`: string ("generic")
* `options`: hash (`{"deviationid":209522027}`)

### Response
Returns a [[Dialog]] with a *LOT* of HTML.


## positionModule
Saves a module config.

### Usage
* Called when exiting a module's settings screen.

### Params
* `pageid`: string (i.e. "16020530")
* `moduleid` (?): string (i.e. "324398321")
* `moduleid` (?): string (i.e. "344422741")
* `zone`: string (i.e. "top_left", list in Response section)
* `position`: number, post-move
* `version` (?): number, pre-move

### Response
Returns an object describing the complete page layout, in order to refresh the UI. Example:

    {"layout":
      {"top_bar":  [{"moduleid":324398324,"position":1,"version":1}],
       "top_left": [{"moduleid":324398325,"position":2,"version":2},
                    {"moduleid":324398326,"position":3,"version":2}],
       "top_right":[{"moduleid":324398327,"position":1,"version":1},
                    {"moduleid":324398329,"position":2,"version":1},
                    {"moduleid":324398328,"position":3,"version":1}],
       "mid_left": [{"moduleid":324398330,"position":1,"version":1}],
       "ad_zone":  [{"moduleid":324398331,"position":1,"version":1}],
       "bottom_right":
                   [{"moduleid":324398332,"position":1,"version":1}]}}


## save
Saves a module config.

### Usage
* Called when exiting a module's settings screen.

### Params
* `user_id`: string (i.e. "160530")
* `gallery_id`: string (i.e. "322741")
* `module` (?): string (i.e. "config")
* `config`: object (i.e. `{"version":"0","featured_id":"190632014","display_mode":"0","customtext":""}`)

### Returns
Returns a [[Dialog]] like `displayModule`, except with `"view":"generic"` instead of `"has_errors":false`.