This class manages interactions with comments, e.g. hide, show, feature, etc.

A list of all available **message type ids** is available in the [[Resource Types]] page.

## addViolation
### Params
* `admin_id`: number
* `item_id`: number (system ID of thing to add violation to)
* `type_id`: number (message type ID?)

## removeViolation
### Params
* `admin_id`: number
* `item_id`: number
* `type_id`: number (message type ID?)

## reportSpam
### Params
* `admin_id`: number
* `item_id`: number
* `type_id`: number (message type ID?)

## unreportSpam
### Params
* `admin_id`: number
* `item_id`: number
* `type_id`: number (message type ID?)

## adminHide
### Params
* `admin_id`: number
* `item_id`: number
* `type_id`: number (message type ID?)

## hide
### Usage
* Called when performing a "hide" action on a comment

### Params
* `comment_id`: number – This is the id to the comment to perform the action on.
* `item_id`: number (e.g. **1** for deviations)
* `type_id`: number (e.g. deviation id)

### Response
* ga_role: string (e.g. "owner")
* ga_type: string (e.g. "deviation")

## unhide
### Params
* `admin_id`: number (unsure?)
* `comment_id`: number – This is the id to the comment to perform the action on.
* `item_id`: number 
* `type_id`: number (message type ID?)

The date at the top of a comment contains all needed information to hide:
`http://comments.deviantart.com/4/3396247/3786087755` => `c[]="CommentAttributes","hide",["3786087755","3396247","4"]`

## feature
### Usage
* Called when choosing "feature" on a comment

### Params
* `comment_id`: number
* `item_id`: number 
* `type_id`: number

The date at the top of a comment contains all needed information to feature:
`http://comments.deviantart.com/4/3396247/3786087755` => `c[]="CommentAttributes","feature",["3786087755","3396247","4"]`

## unfeature
### Params
* `comment_id`: number
* `item_id`: number 
* `type_id`: number (message type ID?)

## lock
### Params
* `admin_id`: number
* `item_id`: number 
* `type_id`: number (message type ID?)

## unlock
### Params
* `admin_id`: number
* `item_id`: number (system ID of thing to add violation to)
* `type_id`: number (message type ID?)

## block
### Params
* `comment_id`: number
* `item_id`: number (system ID of thing to add violation to)
* `type_id`: number (message type ID?)

## removeSpamOnUser
Called after reportSpam? And after `Would you also like to scan for comments by ' + author + ' on your user page, deviations, journals, etc.?` Results in a JS alert `The process of removing spam from your user page, deviations, journals, etc., has started.\nYou will be notified with a note once this is complete.` or `DeviantArt was unable to start the process of removing all spam by this user.\nWe appreciate your effort, and ask you to please try again shortly.`

### Params
* `deviant`