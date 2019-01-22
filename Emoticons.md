## getWriterList
Returns list of all dA emotes.

### Usage
* Called when using the Stash Writer and choosing emoticons (i.e. Add Media)

### Params
* `cachebuster`: int (e.g. "6")

_NOTE:_ You can increment `cachebuster` to force new emoticon list for everyone;  
Changing the number doesn't seem to change anything, it just requires a number.

### Response
* On success, returns a big array containing an object for each emoticon.
    - `w`: int, image width
    - `h`: int, image height
    - `src`: string, link to image
    - `id`: number
    - `emoticon`: string (e.g. `:)`, `=P`, or `:deviantat:`)
    - `hidden`: boolean (e.g. false)

## get

### Params
* _???_: string or number (e.g. **1** and **0** might be the old and new list of emoticons?)
