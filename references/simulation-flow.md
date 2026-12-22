# Simulation flow

How a generated platform is run and judged, once the files in `platform-layout.md` → "Simulation flow files" exist.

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

A platform is brought up in three stages, each **gated on the one before**: coverage gathered from a platform that still
reports errors measures stimulus into a design nobody has shown to be right.

| Stage | Purpose | Configuration | Started by |
| :--- | :--- | :--- | :--- |
| `smoke` | the platform builds and traffic reaches every monitor | smoke test; scoreboards, coverage and fault injection off | the agent, on its own |
| `check` | the DUT behaves as the reference model says | scoreboards on, code coverage off, many seeds | the agent, after smoke has passed and the user has given permission |
| `cov` | the stimulus exercises enough of the DUT | the tests tagged `cov` again, coverage on | the user only |

- **smoke**\
  Run it as often as it takes to fix the generated files. With the scoreboards off, an unfinished reference model cannot
  fail it. The usual failures are a `vif` or config that is not set, and `INVTST` because the package holding the tests
  was never elaborated.
- **check**\
  Report the smoke result and ask, naming the seed count. A permission covers that regression and the replay of its
  failing seeds; a new check regression, after a fix or with more seeds, needs a new one. Run the base test, the
  directed tests and the scoreboard-check test, which confirms that the checkers can fail at all. Only code coverage is
  off here: with `cov_en = 1` the covergroups still sample, but nothing is saved or merged.
- **cov**\
  Run it only when the user asks for coverage. Do not offer it, and do not read a check permission as one. Tests run
  with `--allow-uvm-errors` are not tagged `cov`: they add no stimulus of their own.

The rule follows the tests, not the subcommand: running a check- or cov-tagged test with `run` counts as that stage.

## Regression

`regress` reads `regress.txt` in `<SIM_DIR>`, one test per line, tagged with the stages it belongs to:

```text
# test              stages        options
<Prefix>SmokeTest   smoke
<Prefix>Test        check,cov
<Prefix>ScbTest     check         allow-uvm-errors=<Prefix>Scb
```

`python sim.py regress --stage <stage> --seeds <n>` compiles once, with coverage instrumentation only for `cov`, clears
that stage's old logs, runs each tagged test once per seed, and exits non-zero unless every run passed.

- **Seeds are random and recorded.**\
  The seed is in the log name, `logs/<stage>/<test>_<seed>.log`, and `logs/<stage>/summary.txt` lists every run.
- **A failure is replayed from its seed.**\
  `python sim.py run --test <test> --seed <seed> --debug 1` reruns it with waves recorded; `--debug 2` opens it live in
  Visualizer.
- **Every regression run has a watchdog.**\
  `REGRESS_UVM_TIMEOUT` (default `1ms`) makes a hung test fail with `PH_TIMEOUT`, and a test's own `set_timeout()`
  cannot lift it. Size it well above the longest test. A single `run` has no timeout unless `--uvm-timeout` is given.

## Coverage

- **Only passing runs are merged.**\
  Each run with `--cov 1` saves its own `cov/<test>_<seed>.ucdb`. The `cov` stage merges those of the passing runs into
  `sum.ucdb`, writes the HTML report and says how many failing runs it left out. `cov-merge` on its own merges every
  file in `cov/`.
- **Functional coverage is only as good as the covergroups.**\
  Code coverage, from `+cover=bcefst`, reaches 100% quickly on a small DUT; the covergroups in each `Cov` component say
  whether the interesting cases were hit.

## Pitfalls

- **Give the timeout a unit.**\
  `--uvm-timeout 500us`, never a bare number: `+UVM_TIMEOUT` counts simulator steps, so under `-t 1ps` a bare `1000000`
  is 1 µs, not 1 ms.
- **Do not call `$stop` or `$finish` from a test.**\
  UVM prints its report summary after `final_phase` and then finishes by itself. A test that stops earlier leaves no
  summary, and the run fails as one that did not reach its end.
- **A batch run must have no console input.**\
  `sim.py` starts batch runs with no standard input, so a `vsim` that stops at its prompt reads end-of-input and exits.
  A hand-written wrapper that inherits a console will hang.
