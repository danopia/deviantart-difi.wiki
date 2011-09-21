Appears to be used by the channel browser at the bottoms of pages.

## channelList
Lists the available channels.

### Params
None.

### Response
Returns an array of "fishes". Each fish has a `fishid` and `title`.

Current fishes:
* 3648070 - Newest
* 3648071 - Popular
* 3648072 - Daily Deviations


## nextChannel
Goes forward a channel. Apparently has a good memory.

### Params
None.

### Response
Returns a raw HTML string. And a rather long one, too. It has renderings of deviations in it, and there's not much to parse easily.


## prevChannel
Goes backwards a channel. Apparently has a good memory.

### Params
None.

### Response
Returns a raw HTML string. And a rather long one, too. It has renderings of deviations in it, and there's not much to parse easily.

## reset
Resets app channels?

### Params
None

## setApps
Saves chosen channels

### Params
* `appid`: number

## vote 
Votes on poll in channels at bottom of dA

### Params
* `Poll_id`: number
* `Answer_id`: number

## getPoll
Gets poll for in footer

### Params
* `offset`: number