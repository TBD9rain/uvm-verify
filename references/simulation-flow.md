# Simulation flow

How a generated platform is run and judged. Which files the skill writes into `<SIM_DIR>` — `sim.py`, the file lists,
`regress.txt` — and which constants it sets is in `platform-layout.md`; the rule that every monitor and scoreboard fails
an empty run is in `coding-conventions.md`. This file covers what happens once those files exist.

## The sim.py script

`sim.py` runs from `<SIM_DIR>` and takes **one subcommand per call**:

| Subcommand   | Does                                                                    |
| :----------- | :---------------------------------------------------------------------- |
| `init`       | creates the `work` library and maps UVM                                 |
| `compile`    | compiles the RTL list, then the testbench list                          |
| `optimize`   | runs `vopt` on the top module                                           |
| `run`        | simulates one test once (`--timed` stops at `--sim-time`)               |
| `all`        | `init`, `compile`, `optimize`, `run`                                    |
| `regress`    | builds once, then runs every test tagged for `--stage` (see Regression) |
| `cov-merge`  | merges saved coverage into `sum.ucdb`                                   |
| `cov-report` | merges, then writes the HTML report to `cov_rpt_html/`                  |
| `reload-do`  | writes `reload.do` for re-running inside an open Visualizer             |
| `visualizer` | opens Visualizer on the recorded waves                                  |
| `clean`      | removes every generated output                                          |

Options that matter day to day: `--test`, `--seed`, `--debug 0|1|2` (batch, record waves, live), `--cov 0|1`,
`--uvm-timeout` and `--allow-uvm-errors`; `python sim.py --help` lists the rest.

- **The exit code is the verdict.**\
  A run passes only if `vsim` exits with code 0, the log contains the UVM report summary, no `** Error` or `** Fatal`
  line came from outside UVM (`$error`, `$fatal`, a failed assertion, a design that did not load), and no `UVM_ERROR` or
  `UVM_FATAL` was reported. The verdict line names the condition that failed. A `--timed` run is reported as partial and
  never claims a pass.
- **A test that expects errors names where they come from.**\
  The scoreboard-check test, which injects faults, runs with `--allow-uvm-errors <ID>[,<ID>…]`, listing the report IDs
  of the scoreboards under test (the class name, in the templates). It passes only if at least one `UVM_ERROR` was
  reported and every one carries a listed ID. No errors means the scoreboard missed the injected faults; an error from
  another ID, a `no transaction …` error, a `UVM_FATAL` or a simulator error still fails the run.
- **A vendor simulation library is an option, not an edit.**\
  `--pmi-lib <dir>` (or the `DEFAULT_PMI_LIB` constant) adds `+libext+.v -y <dir>` to the RTL compile, for Lattice PMI
  or an equivalent library of modules the RTL leaves undefined. It is empty by default.

## Simulation stages

A platform is brought up in three stages, each **gated on the one before**: smoke must pass before check is run, and
check must pass before coverage counts for anything. Coverage gathered from a platform that still reports errors
measures stimulus into a design nobody has shown to be right.

| Stage | Purpose | Configuration | Passes when |
| :--- | :--- | :--- | :--- |
| `smoke` | the platform builds and traffic flows | smoke test; scoreboards and coverage off | no `UVM_FATAL`, and every monitor saw a transaction |
| `check` | the DUT behaves as the reference model says | scoreboards on, coverage off, many seeds | every run reports no `UVM_ERROR` / `UVM_FATAL` |
| `cov` | the stimulus exercises enough of the DUT | `check` tests again, coverage on | as `check`; coverage merged from passing runs only |

- **smoke**\
  Proves the tool chain, compile, elaboration and UVM topology work, and that stimulus reaches the DUT. The smoke test
  extends the base test and turns the scoreboards, coverage and fault injection off, so a reference model still being
  written cannot fail it. What stops it passing on nothing is the monitors' non-empty check: an idle run fails with
  `no transaction observed`. The usual failures here are configuration ones — a `vif` or config not set, or
  `INVTST` because the test package was never elaborated.
- **check**\
  Judges the DUT. Every scoreboard compares through the transaction; each one also fails a run in which it compared
  nothing, or which ended with transactions left unchecked. Run the base test, the directed tests and the
  scoreboard-check test over several random seeds; the last one confirms that the checkers can fail at all.
- **cov**\
  Measures the stimulus. The tests tagged `cov` run again with coverage on — code coverage from `+cover=bcefst` and the
  covergroups in each `Cov` component — and only the runs that passed are merged. Tests run with `--allow-uvm-errors`
  are not tagged `cov`: they inject faults on the testbench side and add no stimulus of their own.

### Who may start each stage

| Stage   | Started by                                                          |
| :------ | :------------------------------------------------------------------ |
| `smoke` | the agent, on its own                                               |
| `check` | the agent, after smoke has passed and the user has given permission |
| `cov`   | the user only                                                       |

- **smoke**\
  The agent runs it whenever it needs to, and as often as it takes to fix the generated files.
- **check**\
  Once smoke passes, the agent reports the result and asks before running check, naming the seed count it intends to
  use. A permission covers that regression and the replay of its failing seeds; a new check regression, after a fix or
  with more seeds, needs a new permission.
- **cov**\
  The agent runs it only when the user asks for coverage. It does not start it on its own, does not offer to as part
  of a check permission, and does not treat a check permission as one.

The rule follows the tests, not the subcommand: running a check- or cov-tagged test with `run` counts as that stage.

## Regression

`regress` reads the test list `regress.txt` in `<SIM_DIR>`, one test per line, tagged with the stages it belongs to:

```text
# test              stages        options
<Prefix>SmokeTest   smoke
<Prefix>Test        check,cov
<Prefix>ScbTest     check         allow-uvm-errors=<Prefix>Scb
```

```bash
python sim.py regress --stage smoke
python sim.py regress --stage check --seeds 5
python sim.py regress --stage cov --seeds 5
```

For the stage given, it compiles once (with coverage instrumentation only for `cov`), clears that stage's old logs,
then runs each tagged test once per seed:

- **Seeds are random and recorded.**\
  Each seed is drawn at random and written into the run's log name, `logs/<stage>/<test>_<seed>.log`, and into the
  stage summary, `logs/<stage>/summary.txt`, which lists test, seed, result, error counts and log for every run.
- **The stage passes only if every run passes.**\
  `regress` exits non-zero otherwise, so it can gate a script or CI job directly.
- **A failure is replayed from its seed.**\
  `python sim.py run --test <test> --seed <seed> --debug 1` reruns it with waves recorded; `--debug 2` opens it live in
  Visualizer.
- **Every regression run has a watchdog.**\
  `REGRESS_UVM_TIMEOUT` (default `1ms`) is passed as `+UVM_TIMEOUT=…,NO`, so a hung test fails with `PH_TIMEOUT`
  instead of stalling the regression, and a test's own `set_timeout()` cannot lift it. Size it well above the longest
  test. A single `run` sets no timeout unless `--uvm-timeout` is given, since a debug session may sit in Visualizer for
  a long time.

## Coverage

- **One coverage file per run.**\
  With `--cov 1`, each run saves `cov/<test>_<seed>.ucdb` through `coverage save -onexit`, which fires whether the
  simulation ends on `$stop`, on `$finish` or on the end-of-input quit of a batch run. Runs never overwrite one another.
- **Only passing runs are merged.**\
  The `cov` stage merges the passing runs' files into `sum.ucdb` and writes the HTML report; it reports how many
  failing runs it left out. `cov-merge` on its own merges every file in `cov/`, for ad hoc use.
- **Functional coverage is only as good as the covergroups.**\
  Code coverage of a small DUT reaches 100% quickly; the covergroups are what say whether the interesting cases were
  hit. The video example's single covergroup over frame width and height, sampled with one frame size, reports 1.56%:
  the number is honest, the covergroup is thin.

## Pitfalls

- **Give the timeout a unit.**\
  `+UVM_TIMEOUT` counts simulator steps, which with `-t 1ps` are picoseconds. A bare `1000000` is therefore 1 µs, not
  1 ms — the video example's smoke test, which needs about 12.4 µs, timed out on exactly that. `sim.py` takes the
  value with a unit (`500us`, `2ms`) and converts it using `SIM_RESOLUTION`.
- **A run with 0 errors is not a pass until something happened.**\
  An idle platform reports no errors. The non-empty checks in the monitors and scoreboards are what turn that into a
  failure; do not remove them to make a test "pass".
- **Do not call `$stop` or `$finish` from a test.**\
  UVM prints its report summary after `final_phase` and then finishes by itself. A test that stops earlier, for example
  in `final_phase`, leaves no summary, and the run fails as one that did not reach its end.
- **A batch run must have no console input.**\
  A test that calls `$stop` leaves a batch `vsim` waiting at its prompt. `sim.py` starts batch runs with no standard
  input, so `vsim` reads end-of-input there and exits; a hand-written wrapper that inherits a console will hang.
