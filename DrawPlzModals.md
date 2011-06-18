This object deals with Muro-related modals.

## load_draft
Lists the saved Muro drafts.

### Usage
* When loading drafts in Muro.

### Params
None.

### Response
Returns a basic object with the list's HTML source in the `htmlContent` key.


## progress
Not quite sure what this is used for yet. It contains a bunch of HTML structuring, but the only text is a message about being able to save stuff.

### Usage
* Maybe when loading a drawing?

### Params
None.

### Response
Returns a relatively large HTML string in `htmlContent`.


## save_draft
Dialog to save a draft.

### Usage
* When trying to saving a draft.

### Params
None.

### Response
Return an HTML string in `htmlContent`. The string contains a form, but the list of slots is inserted later by the JS AFAIK.