This class is used to interact with the user [Status Updates](http://fav.me/d9s28ox).

More information about this class can be obtained by studying the [`feed.js`](https://web.archive.org/web/20181221084727/https://s.deviantart.net/css/feed.js) file.

## post_status

### Usage
* When posting a new Status Update from the profile.
* When sharing an existing Status Update with additional message.

### Params
* `submit_content`: string, the new content
* `attachment_type`: number  
  (e.g. **1** if sharing an existing Status Message, **2** if attaching a Deviation)
* `attachment_id`: string (e.g. "Username:[id]" or "[deviationid]" or "")
* `attachment_parent`: string (e.g. "")

### Response
undocumented

## edit_status

### Usage
* When editing a posted Status Update.

### Params
* `edit_id`
* `submit_content`

### Response
undocumented

## delete_status

### Usage
* To remove a posted Status Update.

### Params
* `statusid`: number

### Response
undocumented

## get_edit_form

### Usage
* When editing a Status Update on the Watch feed.

### Params
* `statusid`: number

### Response
undocumented

## preview_status

### Usage
* When previewing a Status Update on the Watch feed.

### Params
* `text`: string

### Response
undocumented

## get_new_form

### Usage
* When clicked on "Share" button on a Status Update in Watch feed

### Params
None

### Response
Returns HTML with Form.

## update_settings

### Usage
undocumented

### Params
* `settings`: object

The `settings` are read from the `.feed-settings-setting` element.

### Response
undocumented
