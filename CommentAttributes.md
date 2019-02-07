This class manages interactions with comments, such as hide, show, feature, report spam and etc.

#### Notes
1. A list of all available **message type ids** is available in the [[Resource Types]] page.
2. The comment link (the date at the top of a comment) includes all the required parameters:  
   `http://comments.deviantart.com/{type_id}/{item_id}/{comment_id}`  

_Example:_  
```
  URL:  http://comments.deviantart.com/4/3396247/3786087755
 call:  c[]="CommentAttributes","hide",["3786087755","3396247","4"]
```

## addViolation
### Params
* `admin_id`: number
* `item_id`: number
* `type_id`: number

## removeViolation
### Params
* `admin_id`: number
* `item_id`: number
* `type_id`: number

## reportSpam
### Usage
* Called when performing a "report spam" action on a comment

### Params
* `comment_id`: number – This is the id to the comment to perform the action on.
* `item_id`: number
* `type_id`: number

### Response
* On success, returned an object:
    - `can_report_all`: boolean (e.g. false)

## unreportSpam
### Params
* `comment_id`: number – This is the id to the comment to perform the action on.
* `item_id`: number
* `type_id`: number

## adminHide
### Params
* `comment_id`: number – This is the id to the comment to perform the action on.
* `item_id`: number
* `type_id`: number

## hide
### Usage
* Called when performing a "hide" action on a comment

### Params
* `comment_id`: number – This is the id to the comment to perform the action on.
* `item_id`: number
* `type_id`: number

### Response
* On success, returned an object:
    - ga_role: string (e.g. "owner")
    - ga_type: string (e.g. "deviation")

## unhide
### Params
* `admin_id`: number (unsure?)
* `comment_id`: number – This is the id to the comment to perform the action on.
* `item_id`: number 
* `type_id`: number

## feature
### Usage
* Called when choosing "feature" on a comment

### Params
* `comment_id`: number – This is the id to the comment to perform the action on.
* `item_id`: number 
* `type_id`: number

## unfeature
### Params
* `comment_id`: number – This is the id to the comment to perform the action on.
* `item_id`: number 
* `type_id`: number

## lock
### Params
* `admin_id`: number
* `item_id`: number 
* `type_id`: number

## unlock
### Params
* `admin_id`: number
* `item_id`: number
* `type_id`: number

## block
### Params
* `comment_id`: number
* `item_id`: number
* `type_id`: number

## removeSpamOnUser
Called after reportSpam? 

* After `Would you also like to scan for comments by ' + author + ' on your user page, deviations, journals, etc.?`
* Results in either:
    - `The process of removing spam from your user page, deviations, journals, etc., has started.\nYou will be notified with a note once this is complete.`
    - `DeviantArt was unable to start the process of removing all spam by this user.\nWe appreciate your effort, and ask you to please try again shortly.`

### Params
* `deviant`: _???_

### Response
undocumented
