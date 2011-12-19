## getFriendAttributesAndGroup
Returns a friendship's attributes.

### Usage
* Called when opening the dialog to modify a DeviantWATCH friendship.

### Params
* `deviant`: string (i.e. "FlameShuken")

### Response
Example content object:

    {"attributes":"11",
     "realname":"the Keepyr of Restaen Island",
     "lists":[],
     "groupid":"0"}


## getFriendsMenu

### Usage
* Called when the "Friends" button is clicked in the menu bar.

### Params
* `???`: number (1)

### Response
Returns an array of friends. Example friend object:

    {"username":"Artfanatic4life",
     "symbol":"~",
     "usericon":"6",
     "realname":"xXColorzXx",
     "groupname":"",
     "groupid":null,
     lastvisit":"3d 20h",
     "avatar":"http:\/\/a.deviantart.net\/avatars\/a\/r\/artfanatic4life.jpg?1"}

`"lastvisit"` can also be "Invisible" instead of a time string.



## setAttributes
Updates a [[DeviantWATCH]] friendship's flags.

### Usage
* Called when submitting the DeviantWATCH friendship status window.

### Params
* `deviant`: string (i.e. "FlameShuken")
* `flags`: number (i.e. 15 (to include scraps)

### Response
Always returns null. Check for success with the response's `status` field.

## removeWatch
Removes friend from watch

### Params
* `username`: string
* `unwatch_bit`: string (what to unwatch e.g. devwatch&tg=polls)

## removeWatchKeepMessages
Removes friend from watch but keeps messages in center?

### Params
* `username`: string
* `unwatch_bit`: string (what to unwatch e.g. devwatch&tg=polls)

## removeAllMessages
Removes all messages by a user?

### Params
* `username`: string
* `query`: string (what to unwatch e.g. devwatch&tg=polls)
* `filter`: string (purpose unknown as of yet)

## getFriendsCount
Removes all messages by a user?

### Params
* None

### Response

Count of friends