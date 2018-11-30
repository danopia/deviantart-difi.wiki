## user_poll_vote
Votes in a poll and returns results.

### Usage
* Called when the user interacts with a running poll.
<br>e.g.: `https://www.deviantart.com/<username>/journal/poll/<pollid>/`

## Params
* `answerid`: string (`"23499178"`)
* `pollid`: string (`"5770761"`)
* `poll_ownerid`: string (`"13461179"`)

## Response
Returns an object which contains a [[Dialog]]-like `"html"` entry (which is used to replace the poll voting UI), and nothing else. If you like, you should be able to scrape the running tally from the HTML.

    {"html":"<div  name=\"gmi-GUserPoll\" id=\"gmi-GUserPoll\" data-gmiclass=\"GUserPoll\" gmi-id=\"5770761\" gmi-gruser_id=\"13461179\" gmi-voted=\"1\"> . . . <\/div>"}

## site_poll_vote
Voting on the "Today" page, undocumented
### Params
* `pollid`
* `answerid`
* `'mc'` (i.e. "today")