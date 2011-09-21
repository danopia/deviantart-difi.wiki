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
* `pageid`: number, id of the page you are trying to submit to
* `???`: string ("gallery", "favourite")

### Response
Returns an array of folders. Example elements (not from the same request):

    ["28527375","February Submissions 2011"]
    ["399764680","Featured"]


## setGroupAttribute
TODO

### Params
* `groupid` (?): number (i.e. 15753461)
* `???`: number (1, 2)
* `???`: number (1)

### Response
Returns null on success.

## getUserCompactHeader
### Params
* `groupname`: string?