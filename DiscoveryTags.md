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
* `deviationids` : array (contains all Deviation ids for which to add tags)

## approveDeviationTags
undocumented
### Params
* `tagnames_approve`
* `deviationids`

## getAutotagsForCategoryPath
undocumented
### Params
* `path` : string