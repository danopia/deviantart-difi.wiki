## user_poll_vote
Votes in a poll and returns results.

### Usage
* Called when the user interacts with a running poll.

## Params
* `answerid`: string (`"8390163"`)
* `pollid`: string (`"12932451"`)
* `poll_ownerid`

## Response
Returns an object which contains a [[Dialog]]-like `"html"` entry (which is used to replace the poll voting UI), and nothing else. If you like, you should be able to scrape the running tally from the HTML.

    {"html":"<div  name=\"gmi-GUserPoll\" id=\"gmi-GUserPoll\" data-gmiclass=\"GUserPoll\" gmi-id=\"1797109\" gmi-gruser_id=\"12932451\" gmi-voted=\"1\"> . . . <\/div>"}

## site_poll_vote
Voting on the "Today" page, undocumented
### Params
* `pollid`
* `answerid`
* `'mc'` (i.e. "today")