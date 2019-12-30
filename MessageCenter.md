This class interacts with the messages in the Message Center (i.e. notifications).

The methods described here can be reverse-engineered by analyzing the source-code presented in the following files:  
- [`messagebox.js`](https://web.archive.org/web/20181206002507/http://s.deviantart.com/styles/jms/pages/messagebox.js)
- [`feed.js`](https://web.archive.org/web/20181206002524/http://st.deviantart.net/css/feed.js)
- [`deviant3.js`](https://web.archive.org/web/20181206002548/http://st.deviantart.net/css/deviant3.js)

## get_views
Used to load subpages in the Messaging system.

### Usage
* Called when entering "stacks" in the UI.
* Called when changing folders in the Message Center.

### Params
* `folderid`: number (e.g. 17054129, see get_folders and get_inbox methods below)
* `messagepath`: string (In `fb_...`, the 'fb' stands for 'feedback'.)
  * "[type]:[msgclass]:[offset]:[length]:[order]:[subset]"
  * "oq:fb_replies:0:20:f:parentid=1862342393" refers to replies to a certain comment.
  * "oq:fb_replies:0:20:f:group=parent" refers to all replies in the inbox folder.
  * "oq:fb_activity:10:20:f:group=item" refers to the second page of the activity notification stack
    (e.g. points, favourites, watches, any types of badges such as cakes, llamas, etc.)
  * "oq:fb_comments:0:20:f:typeid=4,itemid=16020530" refers to comments on a certain profile/page.
    Here, `itemid` is the deviant's user id.
  * "oq:devwatch:0:48:f:tg=deviations,group=sender" stacks Deviations together by sender
  * "oq:devwatch:0:48:f:tg=status,sender=16020530" refers to Status Messages made by a deviant with userid of 16020530.
  * "oq:fb_activity:0:40:f:type=14,resourceid=13461179" refers to all feedback activity of type **14** that is made on an account with user id of `13461179` (i.e. members of the group who changed their role)
  * "oq:fb_activity:0:40:f:type=17,resourceid=3712779" refers to receiving llama badges
    (maybe llamas are one of many resources).
  * "oq:fb_activity:0:40:f:type=1,resourceid=0" can be used to fetch all activity regarding deviants who have watched this account.
  * "oq:fb_activity:0:20:f:group=item" refers to all top-level activity messages.

  **Available classes are**:
  * `oq:fb_comments:0:0:f`    main comments
  * `oq:fb_replies:0:0:f`     main replies
  * `oq:fb_mentions:0:0:f`    account mentions
  * `oq:notes_unread:0:0:f`   unread notes
  * `oq:notices:0:0:f`        hot topics
  * `oq:contests:0:0:f`       contest announcements
  * `oq:fb_activity:0:0:f`    main activity
  * `oq:fb_critiques:0:0:f`   critiques on your own art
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
  * `oq:devwatch_gallection_summaries:0:0:f` _undocumented_

**TODO:** WTF does `oq` and `uq` refer to?

### Response
Return a list of message objects with some HTML.

**Example:**  
 ```json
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
```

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
* When clicking the red 🗙 on a message.
* When using Delete All.
* When selecting "Remove from Notifications" on a message center stack deviation view.

### Params
* `userid`: number (e.g. 17054129)
* `messagepath`: string (e.g. "id:devwatch:3:195947827"; see the Paths subsection)

### Paths
The `messagepath` parameter can reference a bunch of different things.

The first parameter (e.g. `id` or `uq`) addresses how a message is selected, either by a unique id, or a range.  
- `id` addresses a single specific message
- `uq` addresses a series of messages that share a common thing, e.g. by a specific user or a message class

The second parameter (i.e. [msgclass]) denotes the message class, and is constant in every query.  
(refer to the bottom of this subsection for a list of possible classes)

The third parameter (i.e. the number marked as **???** that appears after `[msgclass]`) indicates the type of `msgid`.  

_NOTE:_ As a placeholder for unused parameters, a **0** is used as padding.

Here is a list of possible queries:

* "id:[msgclass]:[**???**:msgid]"
  * "id:correspondence:[msgid]" refers to an individual correspondence. (e.g. group join request or submission request)
    * "id:correspondence:[**1**:id]" refers to a received group join invitation.
    * "id:correspondence:[**2**:id]" refers to a sent request to join a group.
    * "id:correspondence:[**3**:id]" refers to a pending correspondence of [id].
    * "id:correspondence:[**4**:id]" refers to a rejected group join request.
    * "id:correspondence:[**5**:id]" refers to either an accepted or a rejected correspondence.
    * "id:correspondence:[**15**:id]" refers to either an expired correspondence.
  * "id:devwatch:[msgid]" refers to an individual activity by a watched user.
    * "id:devwatch:[**1**:id]" refers to a new user deviation with id of [id].
    * "id:devwatch:[**3**:id]" refers to a new group deviation with id of [id].
    * "id:devwatch:[**7**:id]" refers to a new poll with id of [id].
    * "id:devwatch:[**8**:id]" refers to a new critique with id of [id].
    * "id:devwatch:[**11**:id]" refers to an available commission with id of [id].
    * "id:devwatch:[**13**:id]" refers to a new forum post with id of [id].
    * "id:devwatch:[**14**:id]" refers to a new group journal with id of [id].
    * "id:devwatch:[**16**:msgid]" refers to a username change.
    * "id:devwatch:[**17**:id]" refers to a new user journal with id of [id].
    * "id:devwatch:[**18**:id]" refers to a new user journal with id of [id].  (TODO: What's the difference between **17** and **18**?)
    * "id:devwatch:[**22**:id]" refers to an Status Update with id of [id].
    * "id:devwatch:[**23**:id]" refers to a site poll with id of [id].
  * "id:notices:[**6**:id]" refers to a site topic message [id].  (TODO: WTF is **6**?)
  * "id:bulletins:[**1**:msgid]" refers to an individual Bulletins message [id].  (TODO: WTF is **1**?)
  * "id:fb_critiques:[**2**:id]" refers to a posted Critique by you with id of [id] being accepted by the deviation owner.  (TODO: WTF is **2**? What number is used for rejected critiques?)
  * "id:fb_replies:[id]" refers to an individual reply with comment [id].
  * "id:fb_activity:[msgid]" refers to an individual feedback activity.
    * "id:fb_activity:**1**:0:[whoid]:0" refers to a new watcher with user id of [whoid].
    * "id:fb_activity:**2**:[devid]:[whoid]:0", refers to someone with user id of [whoid] favouriting your deviation with id [devid].
    * "id:fb_activity:**3**:[devid]:[whoid]:[collectionid]", refers to a deviation being added to a collection with id of [collectionid] by a user of id [whoid].
    * "id:fb_activity:**13**:[groupid]:[whoid]:0", refers to a deviant with id of [whoid] who joined the group with id of [groupid].
    * "id:fb_activity:**14**:[groupid]:[whoid]:[rankid]", refers to a deviant with id of [whoid] whose rank (i.e. role) in the group with id of [groupid] was changed to [rankid].
    * "id:fb_activity:**15**:[groupid]:[whoid]:0", refers to a deviant with id of [whoid] who left the group with id of [groupid].
    * "id:fb_activity:**16**:[devid]:[groupid]:0", refers to a deviation with id of [devid] being removed from/by the group with id of [groupid].
    * "id:fb_activity:**17**:[badgeid]:[transferid]:5" refers to receiving a badge with id [badgeid] (e.g. llama badge)  
      (17 means resource, [badgeid] could be a llama badge id)  
      **TODO:** WTF is the last number, `5`?
    * "id:fb_activity:30:[transferid]:[whoid]:0" refers to a points transfer with id of [transferid] from user id of [whoid]
    * "id:fb_activity:31:**0**:[whoid]:[orderid]" refers to a someone with user id of [whoid] giving you Core Membership, with the order id if [orderid]  
    * "id:fb_activity:35:[topicid]:[groupid]:0" refers to a group admin or forum discussion with id of [transferid] being posted to the group with id of [groupid]
    * "id:fb_activity:36:[noteid]:[groupid]:0" refers to a group note with id of [noteid] being posted to the group with id of [groupid]
    * "id:fb_activity:37:[commentid]:[whoid]:[ownerid]" refers to a someone with [whoid] leaving a like on the comment with id of [commentid] and on the [ownerid]'s page.
  * "id:fb_comments:[id]" refers to an individual comment with id of [id].
  * "id:fb_mentions:[typeid]:[itemid]:[mentioned_id]" refers to an individual mention.  
    _NOTE:_ For a list of all object `[typeid]`s, refer to [[Resource Types]].
    * "id:fb_mentions:**1**:[journalid]:[deviationid]" refers to a mention of your deviation with id of [deviationid], on someone's journal with id of [journalid].  
    * "id:fb_mentions:**2**:[journalid]:**0**" refers to a mention of your username on someone's journal with id of [journalid].  
    * "id:fb_mentions:**4**:[commentid]:**0**" refers to a mention of your username on a reply comment with id of [commentid].  
    * "id:fb_mentions:**6**:[statusid]:**0**" refers to a mention of your username on an status message with id of [statusid].  
      (TODO: WTF is the last number?)
* "uq:[msgclass]:[subset]"
  * "uq:devwatch:tg=[msgtype],sender=[whoid]" refers to every [msgtype] that belongs to (is sent by) [whoid].  
     Used by the Delete All feature. [msgtype] can be "deviations", "polls", etc.
  * "uq:fb_comments:typeid=[typeid],itemid=[itemid]" refers to comments on an object of type [typeid] with id [itemid].  
    _NOTE:_ For a list of all object `[typeid]`s, refer to [[Resource Types]].
    * "uq:fb_comments:typeid=1,itemid=503742212" refers to every comment on a deviation with id `503742212`  
      (here, number **1** is object type for deviations, and 503742212 is the deviationid)
    * "uq:fb_comments:typeid=4,itemid=16020530" refers to every comment on the userid `16020530` profile  
      (here, number **4** is object type for profile, and 16020530 is the userid)
    * "uq:fb_comments:typeid=14,itemid=7452906" refers to every comment on a poll with id of `7452906`  
      (here, number **14** is object type for polls, and 7452906 is the pollid)
  * "uq:fb_activity:type=[typeid],resourceid=[itemid]" refers to every feedback type of [typeid] on [itemid]
    * "uq:fb_activity:type=1,resourceid=0" refers to every new watchers that you got
    * "uq:fb_activity:type=2,resourceid=503742212" refers to every favourites on the deviation with id `503742212`
    * "uq:fb_activity:type=13,resourceid=37826444" refers to every deviants joined from group message with group id `37826444`
    * "uq:fb_activity:type=14,resourceid=37826444" refers to every deviants who changed their role on a group with group id `37826444`
    * "uq:fb_activity:type=15,resourceid=37826444" refers to every deviants left from group message with group id `37826444`
    * "uq:fb_activity:type=17,resourceid=3712779" refers to every given badges of badge id `3712779` (e.g. llamas)

The `[msgclass]` are:
- **notices**
- **devwatch**
- **fb_mentions**
- **fb_comments**
- **fb_replies**
- **fb_activity**
- **devwatch_gallection_summaries**
- _etc._

The `[subset]` parameters could contain:
- `sender`: specifies the `userid` of the sender (either user or group)
- `typeid`: possible [[Resource Types]]
- `itemid`: refers to an object id (be it a deviation id, a profile id, etc)
- `parentid`: refers to the parent object
- `type`: refers to a certain type of message class
- `resourceid`: refers to an object id too

Possible message types (i.e. `tg`s) are:
- `critiques`
- `forums`
- `status`
- `status`
- `deviations`
- `journals`
- `polls`
- `activities`

### Response
Returns a simple string, i.e. `"trashed"` on success.

### Javascript Example
_NOTE:_ The `unsafeWindow` is used to access the [[DiFi object]] from the userscript.

```javascipt
var userid  = /{"(\d+),oq:/.exec(document.body.innerHTML)[1];
var lastakt = hintlist[$(this).attr("hintlistid")].msgid;
unsafeWindow.DiFi.pushPost( "MessageCenter", "trash_messages", [userid, "id:fb_activity:"+lastakt], function(a,s) {
    console.log(a,s);
});
```

## move_messages
Moves messages to a custom folder.

### Params
* `new_folderid`: int, the destination folder id (e.g. 87642457)
* `old_folderid`: int, the source folder id (e.g. 87642457)
* `query`: query string (refer to "Paths" subsection of the "trash_messages" method)

See get_folders and get_inbox methods for the `folder_id` parameters.

## move_message
Moves messages to a folder?

**TODO:** Why separate methods that seem to do the same thing?

### Params
* `new_folderid`: int, the destination folder id (e.g. 87642457)
* `old_folderid`: int, the source folder id (e.g. 87642457)
* `message_id`: messages id

## trash_message
Removes messages from the notifications.

### Params
* `path`: string (folder?) ???
* `message_id`: number

## get_folders
Get a list of all custom `folderid`s in the Notifications for a logged-in user.  

This includes (as could be found out so far, in this order):
- custom folders
- the main folder (without a "title", but it's the only one where "is_inbox" has a value, which is 1)
- Groups

This method will _not_ return built-in folders other than **inbox**.

### Params
None

### Response
An array containing the following object for each folder:
* `folder_id`: number (e.g 71335678)
* `is_inbox`: bool (e.g. `false`) – this will be true _only_ for the inbox
* `title`: string (e.g. "My Folder") – will be omitted for the inbox

## create_folder
Creates a folder for organizing notifications

### Usage
* When clicking on the "New Folder" item in the Message Center
* When drag-and-dropping a message on the "New Folder" item in the Message Center

### Params
* `foldername`: string, e.g. "Devious Folder"

If the name is not set, defaults to "Devious Folder".

### Response
* `folderid`: number, an id that is assigned to the new folder.
* `is_inblox`: boolean, should always be `false`
* `title`: string, the name of the folder.

## delete_folder
Deletes a custom folder, along with all the messages in it.

**WARNING:** This method will _trash_ any messages inside the called folder, so be careful!  
It is possible to call the method on the _inbox_ folder, which in turn will delete **everything** in your message center.

### Usage
* When clicking on "Delete Folder" in the Message Center

### Params
* `folderid`: number

### Response
On success, returns null.

On fail, returns:
    - `error`: "ERR_MESSAGE_CENTER_FOLDER_NOT_FOUND"

## rename_folder
Renames a custom folder

### Params
* `folderid`: int, the id of custom folder
* `new_name`: string, the new folder name (e.g. "Awesome stuff")

### Response
Returns null on success.

## get_inbox
Returns the `folderid` of the main inbox.  Very useful!

### Usage
* On the activity feed? _unsure how it's used_

### Params
None

### Response
* `folderid`: number (e.g. 67753623)
* `is_inbox`: boolean (e.g. `true`) – this should never be `false`.

## get_counts
Returns only the number (for the type) of messages.  Very useful!

### Usage
undocumented

### Params
* `folderid`
* `query`: string (e.g. "uq:devwatch:tg=deviations", see above)
  * `query`: "[type]:[msgclass]:[subset]"

### Response
* On success, returns an object:
    - `type`: string (e.g. "uq")
    - `msgclass`: string (e.g. "devwatch")
    - `subset`: string (e.g. "tg=deviations")
    - `status`: number, _???_, e.g. 1
    - `result`: object, e.g.:
        - `count`: number, e.g.: 4259

## ignore_deviation_mention
Ignores deviation mentions in the Message Center?

### Usage
Unknown

### Params
* `deviationid`: number

### Response
undocumented

## placebo_call
See [[Notes#placebo_call]] for explanation.

### Params
None

### Response
Returns null on success.
