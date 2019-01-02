### Second scan delay
You can tune the delay between the first "before" scan finishes
and the second "after" scan starts. The delay is needed just to be
sure the second "after" scan performs any time after alt's login
and can be of high value (though increasing false positives).
You can enter manual value up to 5 minutes (300 seconds).

### Last scan duration info
Ideally the time it takes to perform the first "before" scan
should be less than the time it takes the target to relogin
with an alt. Only the first number matters (last scan), which is green colored.

### Test scan
You can start a test scan cycles to estimate how long does it take for your number of
queries to process. This also may be useful to observe what's happening during
the scan cycles. NOTE: This will choose some random target from the targets list. Consider readding the target after completion to reset its stats.
