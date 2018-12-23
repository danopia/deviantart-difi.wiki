More information about this class can be obtained by studying the following files:

* [`sidebar.js`](https://web.archive.org/web/20181222074034/https://s.deviantart.net/css/sidebar.js)
* [`v6core.js`](https://web.archive.org/web/20181222074017/https://s.deviantart.net/css/v6core.js)
* [`deviantart-network.js`](https://web.archive.org/web/20181222073451/https://s.deviantart.net/css/deviantart-network.js)

## get_result_thumbs

### Usage
* When loading the deviations in the sidebar?

### Params
* `portal_api`: string (i.e. "browse")
* `query_params`: array (example below)

### Example
```json
[
    "browse",
    {
        "mature_filter": true,
        "decoded_order": "newest",
        "view_mode": "small_thumb",
        "enable_small_thumb_view": true,
        "gallery": "dADroid-bot",
        "offset": "0",
        "length": "120"
    }
],
[
    "browse",
    {
        "mature_filter": true,
        "decoded_order": "newest",
        "view_mode": "small_thumb",
        "enable_small_thumb_view": true,
        "favby": "dADroid-bot",
        "offset": "0",
        "length": "120"
    }
]
```
