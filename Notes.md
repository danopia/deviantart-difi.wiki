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


## preview
Previews a note's formatting, optionally including your signature.

### Usage
* When previewing a note.

### Params
* `note`: string
* `signature`: boolean, includes your signature in the note

### Response
Returns an HTML string. Example: `"Hey! :iconrickrollplz: :devart:",true` returns:

    "Hey! <a href=\"http:\/\/rickrollplz.deviantart.com\/\"><img class=\"avatar\"
     src=\"http:\/\/a.deviantart.net\/avatars\/r\/i\/rickrollplz.gif?4\" alt=\":iconrickrollplz:\"
     title=\"rickrollplz\"\/><\/a> <img src=\"http:\/\/e.deviantart.net\/emoticons\/d\/devart.gif\"
     width=\"32\" height=\"17\" alt=\":devart:\" title=\"deviantART\"\/><br \/><br \/>--<br \/>\nHackers
     are not criminals. Hackers are the only people out there to keep crackers and virus coders on the
     run. Hackers are misconstrued by the media, but in reality, they do not cause damage or steal.
     Hackers keep the Internet safe from those who don't."

(like my sig?)