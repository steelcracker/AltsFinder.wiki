**Info:** searching is based on two scan cycles – "before" and "after" potential alt logs in.
Each cycle sends a series of configurable `/who` requests. But there are limitations:
* each `/who` query results are limited by 50 players by the server
* there is a server-side cooldown (around 5 seconds) between subsequent requests
* scan cycle takes time: around `5*(#num-1)` seconds (maybe target can relog faster)
* no way to know beforehand the duration of target's relogin (depends on hardware)

These limitations impose some assumptions and restrictions to be made:
* target is likely to have a favorite zone (or set of zones)
* for major cities splitting queries by race will probably suffice to cover that city
* default set includes 6 - queries which is around 25 secs of "before" scan
* only most playable races are included in the default set (6 out of 10 faction races)

### Step 1: Choose the zone parameter
Think of which zone is the most popular to bind hearthstone to in the current expansion.
Maybe some major faction city. Your first bet is to choose the zone the target logs in to.

### Step 2: Decide on the number of queries
Scan cycle duration should be less than the target's relogin time (see [[settings|Settings-tab-instructions]] for more
info). Relogin for HDDs takes half a minute, so 6-7 queries will have time to process.
Relogin for SSDs is faster - like 10-15 secs, and that's a window for only 2-3 queries.
If you've found at least one alt of a target, you can measure the target's relogin duration
(constant for the particular target) - turn on "show timestamps" in social settings.

### Step 3: Review and choose races to scan
Probably you will have to rotate races periodically, especially if you've decided on a small number of queries.

### Not working?
Go to [[step 1|Search-tab-instructions#step-1-choose-the-zone-parameter]] and try choosing some other zone, they're to be rotated too.