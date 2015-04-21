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
### Params
<!-- * `admin_id`: number (unsure?)
* `comment_id`: number
* `item_id`: number 
* `type_id`: number (message type ID?) -->

## unhide
### Params
* `admin_id`: number (unsure?)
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