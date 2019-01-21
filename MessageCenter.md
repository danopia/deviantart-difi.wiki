This class interacts with the messages in the Message Center (i.e. notifications).

The methods described here can be reverse-engineered by the analyzing the source-code presented in the following files:  
- [`messagebox.js`](https://web.archive.org/web/20181206002507/http://s.deviantart.com/styles/jms/pages/messagebox.js)
- [`feed.js`](https://web.archive.org/web/20181206002524/http://st.deviantart.net/css/feed.js)
- [`deviant3.js`](https://web.archive.org/web/20181206002548/http://st.deviantart.net/css/deviant3.js)

## get_views
Used to load subpages in the Messaging system.

### Usage
* Called when entering "stacks" in the UI.

### Params
* `folderid`: number (i.e. 17054129, see get_folders and get_inbox below)
* `messagepath`: string (In `fb_...`, the 'fb' stands for 'feedback'.)
  * "[type]:[msgclass]:[offset]:[length]:[order]:[subset]"
  * "oq:fb_replies:0:20:f:parentid=1862342393" refers to replies to a certain comment.
  * "oq:fb_replies:0:20:f:group=parent" refers to all replies in the inbox folder.
  * "oq:fb_activity:10:20:f:group=item" refers to the second page of the activity notification stack (i.e. points, favourites, watches, any types of badges such as cakes, llamas, etc.)
  * "oq:fb_comments:0:20:f:typeid=4,itemid=16020530" refers to comments on a certain profile/page. Here, `itemid` is the deviant's user id.
  * "oq:devwatch:0:48:f:tg=deviations,group=sender" stacks Deviations together by sender
  * "oq:fb_activity:0:40:f:type=17,resourceid=3712779" refers to receiving llama badges (maybe llamas are one of many resources).
  * "oq:fb_activity:0:40:f:type=1,resourceid=0" can be used to fetch all activity regarding deviants who have watched this account.
  * "oq:fb_activity:0:20:f:group=item" refers to all top-level activity messages.

  **Available classes are**:
  * `oq:fb_comments:0:0:f`  main comments
  * `oq:fb_replies:0:0:f`   main replies
  * `oq:fb_mentions:0:0:f`  account mentions
  * `oq:notes_unread:0:0:f` unread notes
  * `oq:notices:0:0:f` hot topics
  * `oq:contests:0:0:f` contest announcements
  * `oq:fb_activity:0:0:f` main activity
  * `oq:fb_critiques:0:0:f` critiques on your own art
  * `oq:correspondence:0:0:f` correspondences
  * `oq:devwatch:0:0:f:tg=deviations` deviations
  * `oq:devwatch:0:0:f:tg=groupdeviations` group deviations
  * `oq:devwatch:0:0:f:tg=status` Deviant Status in the Status Update Stack
  * `oq:devwatch:0:0:f:tg=activities` "Miscellaneous"
  * `oq:devwatch:0:0:f:tg=forums` forums responses (no news!)
  * `oq:devwatch:0:0:f:tg=journals` journals
  * `oq:devwatch:0:0:f:tg=polls` polls
  * `oq:devwatch:0:0:f:tg=critiques` critiques from watched people
  * `oq:bulletins:0:0:f` bulletins from groups
  * `oq:zendesk:0:0:f` zendesk replies
  * `oq:devwatch_gallection_summaries:0:0:f` undocumented

**TODO:** WTF does `oq` and `uq` refer to?

### Response
Return a list of message objects with some HTML. Example item:

    {"msgclass":"fb_replies",
     "type":"oq",
     "offset":"0",
     "length":"20",
     "order":"f",
     "subset":"parentid=1862342393",
     "status":1,
     "result":
      {"matches":"2",
       "count":2,
       "hits":
        [{"app":"feedback",
          "ts":"1297055722",
          "spam":["format","<a href=\"#ReportAsSpam\" onclick=\"if . . . return false;\">Report Spam<\/a>"],
          "icon":"<img src=\"http:\/\/i.deviantart.net\/icons\/activity\/deviation.gif\" alt=\"\"\/>",
          "who":"~<a class=\"u\" href=\"http:\/\/msousam.deviantart.com\/\">msousam<\/a>",
          "whoicon":"<a href=\"http:\/\/msousam.deviantart.com\/\"><img class=\"avatar\"  . . . \/><\/a>",
          "title":"<a href=\"http:\/\/msousam.deviantart.com\/art\/Desktop-Face-Humor-bar-196505112\">Desktop Face Humor
                   bar<\/a> by ~<a class=\"u\" href=\"http:\/\/msousam.deviantart.com\/\">msousam<\/a>",
          "body":"Put the link on your print here ok?",
          "preview":["format","%body%"],
          "signature":null,
          "typeid":"1",
          "itemid":"196505112",
          "commentid":"1862347870",
          "display_class":["comment","text"],
          "url":"http:\/\/comments.deviantart.com\/1\/196505112\/1862347870",
          "line":["format","%who% posted a <a href=\"%.url%\">reply<\/a> on %icon% %title%"],
          "original_type":"comment_parent",
          "stack_count":null,
          "msgid":"1862347870"},
         { . . . }
        ]}}

## set_settings
Saves settings for the Message Center.

### Usage
* Called when message lists are reordered.
* Called when the "Stack" option is turned ON or OFF.

### Params
* `settingpath`: string
  * "fb_activity:<i></i>b:list" to reorder the Activity messages to oldest-first, ":f:" for newest-first.
  * "fb_activity:f:list:stack" to enable stacking (default), "fb_activity:f:list:time" to disable stacking.
  * "fb_replies:f:list:stack" for list view of replies, "fb_replies:f:full:stack" for full view.
  * "bulletins:f:preview", "bulletins:<i></i>b:preview"
  * "devwatch/tg=deviations:f:thumb:time"

### Response
Returns `null` on success.


## trash_messages
Removes messages from the notification system.

### Usage
* When clicking the red X on a message.
* When using Delete All.
* When selecting "Remove from Notifications" on a message center stack deviation view.

### Params
* `userid`: number (e.g. 17054129)
* `messagepath`: string (e.g. "id:devwatch:3:195947827"; see the Paths subsection)

### Paths
The `messagepath` parameter can reference a bunch of different things.

The first parameter (e.g. `id` or `uq`) seems to denote how a message is selected, and is constant in every query.

It appears that the number after `[msgclass]` is for denoting type of `msgid`.

* "id:[msgclass]:[**???**:msgid]"
  * "id:correspondence:[**3**:msgid]" points to an individual correspondence [id]. (TODO: WTF is 3?)
    * "id:correspondence:[**5**:msgid]" (TODO: WTF is 5?)
  * "id:devwatch:[**3**:msgid]" points to an individual new deviation [id]. (TODO: WTF is 3?)
  * "id:bulletins:[**1**:msgid]" points to an individual Bulletins message [id]. (TODO: WTF is 1?)
  * "id:fb_replies:[msgid]" points to an individual reply [msgid].
  * "id:fb_activity:1:0:[id]:**0**" points to an activity notification [id] of a new watcher. (TODO: WTF is the last number?)
    * "id:fb_activity:[**2**:msgid]", where [msgid] starts with 2, points to a favouriting.
    * "id:fb_activity:[**3**:msgid]", where [msgid] starts with 3, points to art being added to a collection.
    * "id:fb_activity:17:3712779:[msgid]:**5**" points to when you got a llama (17 means resource, 3712779 means llama badge) TODO: WTF is the last number?
  * "id:fb_comments:[msgid]" points to an individual comment [msgid].
* "uq:[msgclass]:[subset]"
  * "uq:devwatch:tg=[msgtype],sender=[whoid]" points to every [msgtype] which belongs to (is sent by) [whoid]. Used by the Delete All feature. [msgtype] can be "deviations", "polls", etc.
  * "uq:fb_comments:typeid=4,itemid=16020530" points to every comment on a certain profile (or any object, the 4 is object type, see [[Comments]] for more)

The `[msgclass]` could be:
- **notices**
- **devwatch**
- **fb_mentions**
- **fb_comments**
- **fb_replies**
- **fb_activity**
- **devwatch_gallection_summaries**

The `[subset]` parameters could contain:
- `sender`
- `typeid`
- `itemid`
- `parentid`
- `type`
- `resourceid`

Possible `tg`s are:
- `critiques`
- `forums`
- `status`
- `deviations`
- `journals`
- `polls`
- `activities`

The unknown parameter (marked as **`???`**) could be:
- **1** for posted deviations
- **3** for pending correspondence or group join request
- **5** for either accepted or expired correspondence
- **6** for site notices
- **17** for resources, e.g. accepted votes in group folder

**NOTE:** Further discussion about this mysterious number is made [here](http://fav.me/d6bs1y6).

### Response
Returns a simple string, i.e. `"trashed"` on success.

### Javascript Example

    var userid  = /{"(\d+),oq:/.exec(document.body.innerHTML)[1];
    var lastakt = hintlist[$(this).attr("hintlistid")].msgid;
    unsafeWindow.DiFi.pushPost( "MessageCenter", "trash_messages", [userid, "id:fb_activity:"+lastakt], function(a,s) {
        console.log(a,s);
    });
				

## move_messages
Moves messages to a folder?

### Params
* `path`: string (folder?)
* `devid`: number
* `query`: query string

## move_message
Moves messages to a folder?

### Params
* `path`: string (folder?)
* `devid`: number
* `message_id`: messages id

## trash_message
Removes messages from the notifications.

### Params
* `path`: string (folder?) ???
* `message_id`: messages id

## get_folders
Get a list of all custom `folderid`s in the Notifications for a logged-in user.  
This includes (as could be found out so far, in this order):
* custom folders
* the main folder (without a "title", but it's the only one where "is_inbox" has a value, which is 1)
* Groups

This method will _not_ return built-in folders other than **inbox**.

### Params
None

### Response
An array containing the following object for each folder:
* `folder_id`: number (e.g 71335678)
* `is_inbox`: bool (e.g. `false`) – this will be true _only_ for the inbox
* `title`: string (e.g. "My Folder") – will be omitted for the inbox

## create_folder
Creates a folder, if name not set, defaults to Devious Folder

### Params
* `foldername`: string

## delete_folder
Deletes a folder

### Params
* `folderid`: number

### Response
* `status`: 'SUCCESS'
* `content`: null

## rename_folder
Renames a folder

## Params
* `folderid`: string ??
* `new_name`: string

## get_inbox

### Usage
Returns the `folderid` of the main inbox.  Very useful!

### Params
None

### Response
* `folderid`: number (e.g. 67753623)
* `is_inbox`: boolean (e.g. `true`) – this should never be `false`.

## get_counts

### Usage
Returns only the number (for the type) of messages.  Very useful!

### Params
* `folderid`
* `query` (e.g. "uq:devwatch:tg=deviations", see above)

## ignore_deviation_mention
undocumented

### Params
* `deviationid`

## placebo_call
See [[Notes#placebo_call]].

### Params
None