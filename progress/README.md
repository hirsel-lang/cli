# hirsel.ai/progress

A progress spinner for Hirsel command-line programs, written to stderr, with a one-line
fallback for pipes. The package lives in the `progress` directory of the cli repository and
uses `std@1` and `hirsel.ai/term@1`. Its functions reach `Stderr` and `Clock`, so only a
program that shows progress grants `Clock`. Depend on it with a Git locator whose `dir` is
`"progress"`.

## Progress

`progress.start(err, label)` writes an initial frame to a terminal or a
single `label...` line to a pipe. The caller passes the returned state to
`progress.update(mut p, err, clock)` from its work loop and calls
`progress.stop(take p, err)` to clear the terminal line. Use the same
stderr throughout.

The first terminal update reads the clock to start the interval. Subsequent
updates redraw at most once per 100 ms. A pipe needs only the start line.
Progress sanitizes the label, reads the clock only for a terminal, and keeps
the cursor visible. It uses stderr and the passed clock, with no task grant.
