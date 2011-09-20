## banIPOfUser
* This is probably one of the lesser used admin functions, or maybe we just don't hear about the people who get this used on them.

### Usage
* Used by admins to ban not just the account, but the computer address (IP) of a user

### Params
* `user_id`: number(?)
* `howlong`: number ( 0 is forever )
* `banreason`: string (?)

## banEmailOfUser
* Makes a curtain user's email unusable on DA.

### Usage
* Used by admins to ban the email of a user.

### Params
* `user_id`: number(?)
* `howlong`: number ( 0 is forever )
* `banreason`: string (?)

## banEmailProviderOfUser
* Makes it so a user is unable to use a certain email provider such as GMail.

### Usage
* Used by admins to ban the email provider of a user.

### Params
* `user_id`: number(?)
* `howlong`: number ( 0 is forever )
* `banreason`: string (?)

## banFromForums
### Params
* `user_id`: number(?)

## banFromOrdering
### Params
* `user_id`: number(?)
* `reason`: string(?)

## banFromPortfolio
### Params
* `user_id`: number(?)

## banFromUsingDrawTool
### Params
* `user_id`: number(?)

## banUser
### Usage
* Used by admins to ban an account

### Params
* `user_id`: number(?)
* `howlong`: number ( 0 is forever )
* `banreason`: string (?)
* `deleteallcontent`: bool ( 1, 0 )
* `mark_all_comments_as_spam`: bool ( 1, 0 )

## banUserFromCritiques
### Params
* `user_id`: number(?)

## banUserFromHelpDesk
### Params
* `user_id`: number(?)

## banUserFromShoutbox
### Params
* `user_id`: number(?)
* `how_long`: number(?)

## blockUserFromMature
### Params
* `user_id`: number(?)

## getReleaseForms
### Params
* `deviantion_id` : number

## unbanFromUsingDrawTool
### Params
* `user_id`: number(?)

## unbanFromForums
### Params
* `user_id`: number(?)

## unbanFromOrdering
### Params
* `user_id`: number(?)
* `reason`: string(?)

## unbanFromPortfolio
### Params
* `user_id`: number(?)

## unbanUser
### Params
* `user_id`: number(?)

## unbanUserFromCritiques
### Params
* `user_id`: number(?)

## unbanUserFromHelpDesk
### Params
* `user_id`: number(?)

## unbanUserFromShoutbox
### Params
* `user_id`: number(?)

## unblockUserFromMature
### Params
* `user_id`: number(?)

## gruserPageReset
### Params
* `gruser_id`: number(?)

## gruserModuleRemove
### Params
* `gruser_id`: number(?)

## galleryFolderDisableCSS
### Params
* `gallery_id`: number(?)

## changeChatroomOwner
### Params
* `username`: string
* `reason`: string

## zapJournalFromTodayPage
### Params
None

## unzapJournalFromTodayPage
### Params
None

## deleteUserJournal
### Params
* `journal_id`: number?