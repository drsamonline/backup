# The suite passes 19 assertions, then stops producing output

Found on 2026-12-22 while running `node gate-kit.js claims` against this repository. Recorded because
the sweep could not finish the suite, and a guess would be worse than a location.

**What happens.** `python3 -u tests/test_backup.py` prints 19 `PASS` lines and then nothing. It does not
fail, and it does not finish: two runs were killed at 250 and 290 seconds with the output ending at the
same place.

    PASS  one repo unbacked -> the run FAILS
    PASS  ...and names the repo it could not take
    PASS  ...and still reports the count it did take
    <nothing>

**Where it stops.** The next line of the suite is

```python
rc, out = _run_all(set())
ok("everything backed up -> the run passes", rc == 0)
```

`_run_all` says in its own docstring that it runs `main()` "against a fake GitHub", and it stubs four
things: `B.all_repos`, `B.dump_one`, `B.pick_dumps_repo` and `B.write_manifest`. The first 19 assertions
use the same helper and pass, so the stubs work. **The 20th call differs only in passing an empty
`failing` set** — every repo is expected to dump — and it is the call that blocks.

So either `main()` reaches something the four stubs do not cover on the all-succeed path, or one of the
stubbed functions is called with arguments the stub does not match and the real one runs. Either way the
effect is the same: **a check that should fail fast blocks instead**, which is the shape this plan keeps
finding — a check reporting the machine, or in this case reporting nothing at all.

**What was not done, and why.** The obvious next step is to run `main()` under a traceback on a signal,
which needs a debugger and a longer wall-clock window than the sandbox gives one command. It is a
five-minute job on a machine that can run the suite to completion, and it is the owner's call whether the
fix belongs in the harness (stub the fifth thing) or in `main()` (a network call that should not be on
this path).

Until then `claims` is **red, with this location recorded** — not green, and not "unfinished".
