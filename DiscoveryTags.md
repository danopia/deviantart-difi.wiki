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
* array (contains all tags to be removed)
* array (contains all Deviation ids from which to remove tags)

## addDeviationTags
### Usage
When adding a tag from http://my.deviantart.com/tags/
### Params
* array (contains all tags to be added)
* array (contains all Deviation ids for which to add tags)

## approveDeviationTags
undocumented

## getAutotagsForCategoryPath
undocumented
### Params
* `path` : string