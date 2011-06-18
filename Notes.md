TODO: I need to work with dA notes before I can fill this in more.

## display_folder
Loads a Notes folder.

### Usage
* When navigating Notes.
* When loading the initial Notes screen.

### Params
* `folderid`: number, i.e. 1 for inbox
* `offset`: number, i.e. 0
* `deselectnote`: boolean, i.e. true

### Response
Returns basic info. Resembles a [[Dialog]] but the content is in `body` instead of `html`.

    {"html":null,
     "folderid":"1",
     "downloads":[],
     "title":null,
     "css":"",
     "deps":[],
     "dwaitcalls":[],
     "deselectnote":true,
     "pageData":[],
     "offset":0,
     "body":"    \n    <div class=\"h\" id=\"current-folder\"> . . . <\/div> <!-- #current-folder -->\n    "}

## placebo_call
Does nothing?

### Usage
* Loaded with the "Send a Note" menu.

### Params
None.

### Response
Returns null.

    {"html":null,
     "folderid":"1",
     "downloads":[],
     "title":null,
     "css":"",
     "deps":[],
     "dwaitcalls":[],
     "deselectnote":true,
     "pageData":[],
     "offset":0,
     "body":"    \n    <div class=\"h\" id=\"current-folder\"> . . . <\/div> <!-- #current-folder -->\n    "}