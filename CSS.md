## allowed
### Params
* `id` : int (i.e. "15722926")

## needsAgree
### Usage
Probably called when checking if the terms of using/editing a Journal Skin need to be agreed with?
### Params
* int
* int

## acceptTerms
### Usage
Called when agreeing to the terms of using/editing a Journal Skin
### Params
* int
* int

Example: `["2","10152478"]`

## loadskin
### Usage
When loading a skin. Returns skin CSS + Footer + Header
### Params
* `id`: int
* `type` : string (i.e. "journal")
* `id`: int