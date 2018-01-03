1. Look at new relic reports for pointers to bottlenecks (login required)

1. Look at an environment, like `cc elsa.capi.land`

1. Find hotspot endpoints

1. Turn on mysql logging in the CC and restart

1. Construct scripts that hit the endpoint with `hey`. If `hey` isn't on your machine install it with `go get -u github.com/rakyll/hey`.

1. Observe pre-fix times issued by database, and log average and 90%-ile
times by `hey`

1. Apply fix and restart CC

1. Rerun script and check the times for differences.  If there's an
improvement and tests pass, this fix is probably good.
