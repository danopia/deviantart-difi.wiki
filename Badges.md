## checkUser
Seems to check user privs?

### Usage
Check user privs to pop sign up if needed

### Params
None

### Response
Returned null in the wild


## getModal
Returns a modal [[Dialog]] that would give a badge.

### Usage
* Called/loaded when the "give" button is clicked for a certain badge.

### Params
* `badge`: string (i.e. `"llama"`)
* `deviantid`: number (Deviant to give badge to, i.e. 181319)

### Response
Returns a typical [[Dialog]] object. Example:

    

## giveBadge
Actually gives a badge to a user.

*NOTE*: Request includes the user's password!

### Usage
* Called/loaded when the "give" modal dialog is submitted.

### Params
* `badge`: string (i.e. `"llama"`)
* `deviantid`: number (Deviant badge was given to, i.e. 181319)
* `???`: string ("1") (TODO: redundant badge type? quantity?)
* `password`: string (current user's password, used for verification)
* `???`: number (1) (TODO: redundant badge type? quantity?)
* `???`: number (0) (TODO: cost?)
* `???`: string (TODO: appears to be a bytearray and/or checksum?)
* `tradeid`: number, 0 if no trade (i.e. 8919)

### Response
Returns some info on the target, their badge, and a notification.

    {"user":
      {"userid":181319,
       "username":"snowmask",
       "realname":"... DANGER ZONE!!",
       "joindate":"1001220377",
       "symbol":"`",
       "usericon":"57",
       "gender":"f"},
     "badge":
      {"id":null,
       "typeid":1,
       "name":"llama",
       "title":"Llama",
       "description":"Llamas are awesome!",
       "html":"<div class=\"badge-stack badge-variant-normal badge-llama\" title=\"Llama: Llamas are awesome!\"  name=\"gmi-GBadge\" id=\"gmi-GBadge\" data-gmiclass=\"GBadge\" gmi-badgetypeid=\"1\"><img src=\"http:\/\/st.deviantart.net\/badges\/llama.gif\" alt=\"\"  \/><\/div>",
       "rules":["This badge can be given by you only once to each person."],
       "position":null,
       "url":"http:\/\/.deviantart.com\/badges\/llama\/"},
     "tradeid":8919,
     "quantity":1,
     "html":"    <div class=\"modal-dialog badgeModal\" id=\"givebadgeModalReceipt\" style=\"display:none;\"> . . . <\/div>",
     "url":"http:\/\/snowmask.deviantart.com\/badges\/361\/"}

## setBadgeDisplay
### Usage
When switching Llama levels
### Params
* `???`: numbers
* `???`: numbers
* `???`: numbers

## unfeatureBadge
### Usage
When removing one Badge from Featured Badges
### Params
* `gruser_id`
* `badgeid?`

## unfeatureAllBadges
### Usage
When clicking "Clear all featured badges"
### Params
* `gruser_id`

## removeTrade
### Params
* `trade_id`

## featureBadge
### Params
* id
* id
* id