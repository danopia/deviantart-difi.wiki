## preview
### Usage
When previewing within the Critique box. Returns formatted preview.
### Params
* `textfield value`: string

## vote
### Usage
When voting if a Critique was fair or unfair.
### Params
* `critiqueid`: number
* `fair`: boolean (`true` for fair, `false` for not fair)
### Response
A string that is displayed on the place of vote buttons, e.g.:

    You thought it was fair

## submit
### Usage
When posting a new critique to a deviation
### Params
* `deviationid`: number
* `textfield value`: string
* `ratings`: array, containing double the amount of stars (0-5 become 0-10, e.g. 3.5 becomes 7)  
    In the following order:
    - `vision`
    - `originality`
    - `technique`
    - `impact`
* `validate_key`
* `validate_token`
#### Response
undocumented

## delete
### Usage
When deleting a posted critique from a deviation
### Params
undocumented
### Response
undocumented
