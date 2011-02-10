## fetchGroupListForLub
Unknown purpose.

### Usage
* Seen called along with [[Aggregations]].`get_galleries_initial` and [[Gallections]].`create_featured` when initiating a Drag-and-Drop action.

### Params
None

### Response
Returned an empty array. (TODO)


## findSubmittableFolders
Lists the folders on some profile that you can submit deviations to.

### Usage
* Called when submitting artwork to a group etc.

### Params
* `pageid`: string, id of the page you are trying to submit to
* `???`: string ("gallery") (TODO: other values...?)

### Response
Returns an array of folders. Example element:

    ["28527375","February Submissions 2011"]