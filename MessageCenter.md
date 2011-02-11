## get_views
Used to load subpages in the Messaging system.

### Usage
* Called when entering "stacks" in the UI.

### Params
* `???`: number (i.e. 17054129)
* `messagepath`: string
  * "<type>:<msgclass>:<offset>:<length>:<order>:<subset>"
  * "oq:fb_replies:0:20:f:parentid=1862342393" refers to replies to a certain comment.
  * "oq:fb_comments:0:20:f:typeid=4,itemid=16020530" refers to comments on a certain item.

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


## trash_messages
Removes messages from the notification system.

### Usage
* Called when clicking the red X on a message,
* Or when using Delete All.

### Params
* `???`: number (i.e. 17054129)
* `messagepath`: string (i.e. "id:devwatch:3:195947827"; see the Paths subsection)

### Paths
The `messagepath` parameter can reference a bunch of different things. I'm not sure what the number after "devwatch" or other "id" msgclasses is for, maybe offset?

* "id:<msgclass>:..."
  * "id:correspondence:**3**:<id>" points to an individual correspondence <id> in [[DeviantWATCH]]. (TODO: WTF is 3?)
    * "id:correspondence:**5**:<id>" TODO: WTF is 5?
  * "id:devwatch:**3**:<id>" points to an individual new deviation <id> in [[DeviantWATCH]]. (TODO: WTF is 3?)
  * "id:bulletins:**1**:<id>" points to an individual Bulletins message <id>. (TODO: WTF is 1?)
  * "id:fb_replies:<msgid>" points to an individual reply <msgid>.
  * "id:fb_activity:**1**:**0**:<id>:**0**" points to an individual activity message <id>. (TODO: WTF are everything else???)
    * "id:fb_activity:**17**:**3712779**:<id>:**4**" TODO: WTF are everything else???
  * "id:fb_comments:<msgid>" points to an individual comment <msgid>.
* "uq:<msgclass>:<subset>"
  * "uq:devwatch:tg=<msgtype>,sender=<whoid>" points to every <msgtype> which belongs to (is sent by) <whoid>. Used by the Delete All feature. <msgtype> can be "deviations", "polls", etc.

### Response
Returns a simple string, i.e. `"trashed"` on success.