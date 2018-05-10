## getAutotagsForCategoryId
### Usage
Called when submitting a Deviation? Returns nothing.
### Params
* `category id` : int (i.e. "1123")

## complete
### Usage
Autocomplete for tags. Returns list of suggested tags based on input
### Params
* `query` : string
### Response
Returns an array of completed tags on success, e.g.:
```
"response": {
    "status": "SUCCESS",
    "content": [
        "query1",
        "query2",
        "..."
    ]
}
```

If no autocomplete results are found, a `FAIL` status is usually generated:
```
"response": {
    "status": "FAIL",
    "content": {
        "error": "No autocomplete results"
    }
}
```

## removeDeviationTags
### Usage
When removing a tag from http://my.deviantart.com/tags/
### Params
* `tagnames_remove` : array (contains all tags to be removed)
* `deviationids` : array (contains all Deviation ids from which to remove tags)

## addDeviationTags
### Usage
When adding a tag from http://my.deviantart.com/tags/
### Params
* `tagnames_add` : array (contains all tags to be added)
* `deviationids` : array (contains all deviation ids for which to add tags)
### Response
* `"status": "SUCCESS"` : on successful
* `""content": 3` : `???` (**TODO**)

## approveDeviationTags
undocumented
### Params
* `tagnames_approve`
* `deviationids`

## getAutotagsForCategoryPath
undocumented
### Params
* `path` : string