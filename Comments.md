## post
Posts a comment on anything that can be commented on.

When replying to a comment, the `typeid`/`itemid` params still refer to the root object.

### Usage
* When submitting a new comment on anything, e.g. journals, deviations, profile pages, etc.
* When replying to an existing comment.

### Params
* `comment`: string (e.g. "Hey, what's up? :P")
* `itemid`: number, id of the object you're commenting on (e.g. "38345086")
* `parentid`: number, 0 if no parent comment
* `typeid`: string, type of the object you're commenting on (e.g. 4 for the profile page)
* `moodid`: number, 0 if no mood

An extensive list of `typeids` is available in the [[Resource Types]] page.

### Response
The response includes an HTML version of the comment (with and without all the dA trash) and some info about it. Basically has enough info to display the stock HTML representation or stick it in your own view.

    {"success":true,
     "body":"Hey, what's up? <img src=\"http:\/\/e.deviantart.net\/emoticons\/letters\/=p.gif\" width=\"15\" height=\"15\" alt=\":P\" title=\":P (Lick)\"\/>",
     "id":1865963218,
     "typeid":5,
     "itemid":38345086,
     "parentid":0,
     "velocity":false,
     "owner_userid":16076817,
     "ts":1297300063,
     "username":"danopia",
     "symbol":"~",
     "usericon":"10",
     "commentid":1865963218,
     "attributes":0,
     "mood":0,
     "html":"\n    <div class=\"ccomment ch\"  name=\"gmi-CComment\" id=\"gmi-CComment\" data-gmiclass=\"CComment\" 
             gmi-commentid=\"1865963218\" gmi-itemid=\"38345086\" gmi-typeid=\"5\" gmi-private=\"0\" gmi-hidemoods=\"1\" 
             gmi-allowdrawings=\"1\" gmi-splitid=\"16076817\"> . . . <\/div>"}

## preview
Previews a comment while typing them, parses all formatting into HTML.

### Usage
* When previewing a comment.

### Params
* `TextToSave`: string (e.g. "Hey, what's up? :P")
* `previewHasThumbs`: string (e.g. "1")

### Response
Returns a simple string with the HTML version of the comment. Example:

    "Hey, what's up? <img src=\"http:\/\/e.deviantart.net\/emoticons\/letters\/=p.gif\" width=\"15\" height=\"15\" alt=\":P\" title=\":P (Lick)\"\/>"

## preview_v2
Previews a comment, parsing all formatting into HTML, new dA call.

### Usage
* When previewing a comment.

### Params
* `TextToSave`: string (e.g. "Hey, what's up? :P")
* `previewHasThumbs`: boolean, e.g. "1" 
* `typeid`: number, e.g. "1" 
* `itemid`: number, e.g. "426223868" 

### Response
Returns a simple string with the HTML version of the comment.

### JS Example (from dAhub Contest widget):

    DiFi.pushPost("Comments","preview_v2",[zwiicon,"1","1","426223868"],function(success, data){
        var imgrex=/<a (?:[^>]*?)><img (?:[^>]*?)><\/a>/gi;
        var iconlist=data.response.content.match(imgrex);
        $("<div id='dahub_icon_temp'>").attr("data",JSON.stringify(iconlist)).appendTo($("body"));
        $("#dAhub_CM_Tab.selected").click();
    });
    DiFi.send();


## getBodies
Returns HTML text and signature of the specified comment

### Usage
* When viewing a comment?

### Params
* `comment_id`: number
* `type_id`: number
* `item_id`: number
* `user_id`: number (for sig)

### Response
Returns the comment in HTML

* **text:** the comment body
* **signature:** the user's signature (defaults to `null`)

## getParent
Returns parent?

### Usage
In Message Center "View Original"?

### Params
* `comment_id`: number
* `item_id`: number

### Response
Returns the comment in HTML

## getArtistComment
`REMOVED` Grabs the artist comment for a deviation

### Params
* `deviation_id`: number

## getThread
`REMOVED` Grabs thread

### Params
* `typeid`: number
* `item_id`: number (item id of thread you want)
* `unknown`: number

## post_from_messagecenter
undocumented

### Params
* `TextToSave`
* `itemid`
* `parentid` or 0
* `typeid`
* `ownerid` or 0
* `remove_message_after_reply` (1 or 0, if checked or unchecked)

## getThreadRange
### Params
* `itemid` : id
* typeid` : id
* int (i.e. 0)
* `count_per_page` : int

## edit
undocumented

## filmPost
undocumented, almost definitely for posts on films, especially when commenting while the film is playing

### Params
* `TextToSave`
* `itemid`
* `parentid` or 0
* `typeid`
* `ownerid` or 0
* `time_index` or 0

## getTemplates
`REMOVED`

## getEditBody
Returns body of a comment in the edit field?

### Params
* `itemid`: int
* `commentid`: int
* `typeid`: int

### Response
On success, returns string.

## getLimitedComments
### Params
* `COMMENT_DEVIATION`
* itemid
* id (0?)
* `offset` : int
* `limit + 1` : int

## getAnnotations
### Usage
Seems to return form with how to display the comments (Nested/Threaded/Flat, Oldest First/Newest First).
### Params
* `comment_typeid`
* `deviationid`
* `time_index_beg`: int
* `time_index_end`: int
* `offset`: int