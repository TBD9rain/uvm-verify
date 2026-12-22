# UVM platform layout

This reference describes how the individual templates in
`third_party/uvm-snippet/ai-skill/templates/` fit together into one coherent UVM
verification platform: the file set, the naming convention, the interface the
class templates assume, and how the components are wired. Read it before
generating a **full platform**; for a single component you usually only need the
one template plus this file's naming notes.

Three other references complete it:

- `coding-conventions.md` — how the code inside each file must be written.
- `platform-reuse.md` — only when this platform reuses a verified block, or a
  higher-level platform will reuse this one: package split, per-package file
  lists, `bind`.
- `simulation-flow.md` — how the emitted platform is run and judged.

## Canonical file set and include order

`ultisnips/systemverilog/package.snippets` (template `package`) fixes the
platform's file set and the order in which the class files are included:

```text
Config.sv   Txn.sv   Drv.sv   Mon.sv   Agt.sv
RefMdl.sv   Scb.sv   ScbFI.sv Cov.sv   Env.sv   Seq.sv   Test.sv
```

These are the **canonical role tokens**; emitted files carry the DUT prefix
(see "Naming convention"). There is **no `Sqr.sv`**: the sequencer is a typedef
the package declares immediately after `` `include "Txn.sv" ``, and only an
extended sequencer class gets a file (`coding-conventions.md` → "Sequencer:
type specialization by default").

Around these classes sit the package (`<dut>_tb_pkg`, template `package`), the
top module (`<dut>_tb`, template `testbench`) and one DUT interface per clock
domain (template `interface`). A block reused by a higher-level platform has
three packages instead of one (`platform-reuse.md`).

## Component catalog

| Canonical file | Template `id` | Default class | UVM base | Instance | Role |
|----------------|---------------|---------------|----------|----------|------|
| `Config.sv`  | `config` | `Config` | `uvm_object` | `cfg` | Holds one virtual interface handle per clock domain and the run-time enables (`drv_en`, `scb_en`, `fault_inject_en`, `cov_en`, `ref_latency`). Distributed via `uvm_config_db`. |
| `Txn.sv`     | `transaction__uvm-transaction` body + the four `transaction__reload-*` helpers | `Txn` | `uvm_sequence_item` | — | Transaction item: fields plus `do_copy`/`do_compare`/`convert2string`/`do_print`. No `` `uvm_field_* `` registry. |
| *(no file)*  | `sequencer__uvm-sequencer-type-specialization` (default) / `sequencer__uvm-sequencer-extended-class` | `Sqr` | `uvm_sequencer #(Txn)` | `sqr` | Lives inside the agent. The default typedef is declared in the package; only the extended class (a sequencer carrying handles) gets a `<Prefix>Sqr.sv`. |
| `Drv.sv`     | `driver` | `Driver` | `uvm_driver #(Txn)` | `drv` | Drives via the `drv_mp` modport; waits on `vif.cb`, `vif.rst_n`. |
| `Mon.sv`     | `monitor` | `Monitor` | `uvm_monitor` | `mon` | Samples via the `mon_mp` modport; publishes on `ap`. Uses `vif.clk`, `vif.clk_cnt`. |
| `Agt.sv`     | `agent` | `Agent` | `uvm_agent` | `iagt`/`oagt` | Wraps `sqr`+`drv`+`mon`+`ap`; active/passive from `cfg.drv_en`. |
| `RefMdl.sv`  | `model` | `Model` | `uvm_component` | `mdl` | Reference model; `imon_getp` in, `scb_putp` out. |
| `Scb.sv`     | `scoreboard` | `Scoreboard` | `uvm_scoreboard` | `scb` | Value check via `exp.compare(obs)` + latency check; ports `imon_getp`, `omon_getp`, `mdl_getp`. |
| `ScbFI.sv`   | `faultinjector` | `FaultInjector` | `uvm_component` | `fi` | Optional fault injection between output monitor and scoreboard; `imp` in, `ap` out. |
| `Cov.sv`     | `coverage` | `CoverageCollector` | `uvm_component` | `cov` | Functional coverage; `imon_getp` in. |
| `Env.sv`     | `environment__uvm-environment` (single) / `environment__uvm-integrated-environment` (nested) | `Environment` | `uvm_env` | `env` | Instantiates agents/model/scoreboard/coverage/fault-injector and the connecting FIFOs. |
| `Seq.sv`     | `sequence__uvm-sequence` (+ `sequence__uvm-virtual-sequence`) | `Sequence` | `uvm_sequence #(Txn)` | `seq` | Stimulus; `p_sequencer` bound. |
| `Test.sv`    | `test__uvm-test` (+ `test__uvm-test-to-extend`, `test__uvm-test-to-verify-scoreboard`, `test__uvm-smoke-test`) | `Test` | `uvm_test` | — | Builds `env`, distributes `cfg`, starts `Seq` on `env.iagt.sqr`. |

## Clock-domain partitioning

**The clock domain is the primary partitioning boundary.** A DUT whose ports
span several clocks is verified as one domain per clock, not as one big agent
set:

- **One interface per clock domain**, named `<dut>_<domain>_if.sv` (e.g.
  `video_frame_data_if.sv`). Each carries its own `clk`, `rst_n`, `cb` clocking
  block, `clk_cnt` counter and modports. A single-clock DUT keeps the plain
  `<dut>_if.sv` name.
- **One driver and one monitor per domain.** A driver or monitor never samples
  or drives across two clocks; crossing happens inside the DUT, or in the
  reference model, never in a component's `@` waits.
- **Component sets live in per-domain sub directories** `<TB_DIR>/class/<Domain>/`
  and carry the domain in the class prefix (`<Prefix><Domain>Drv`, …).
- **`Config` holds one virtual interface handle per domain** (`vif_<domain>`),
  or one `Config` object per domain when the enables differ per domain too.
- **`uvm_config_db` keys carry the domain name** — `set(this, "<domain>_env",
  "cfg_<domain>", …)`. Without that, two domains setting the same key silently
  overwrite each other.
- **The `iagt` / `oagt` / `imon` / `omon` handles take no domain prefix**
  (`coding-conventions.md` → "Naming").
- **`clk_cnt` is per domain, so latency is only meaningful within a domain.**
  The counters are not co-sourced and do not tick at the same rate. A
  scoreboard that checks latency across domains must state which domain's
  `clk_cnt` is the reference and convert the other side, or drop
  `latency_check` and keep the value check only. Say which, explicitly, in the
  generated scoreboard.

## Naming convention

**Every file's base name (before `.sv`) must equal the identifier it defines.**
This keeps the package `` `include `` list, the UVM factory type names, and the
files lined up one-to-one, and implies **one primary definition per file**. A
method-only snippet (e.g. the `transaction__reload-*` helpers) is inserted into
the relevant class file, not given a file of its own.

Two casing styles, by scope:

- **Classes** — PascalCase: a user-chosen DUT prefix + the canonical role token
  (`Config`, `Txn`, `Sqr`, `Drv`, `Mon`, `Agt`, `RefMdl`, `Scb`, `ScbFI`, `Cov`,
  `Env`, `Seq`, `Test`). E.g. prefix `CtrlMgr` → class `CtrlMgrMon` in file
  `CtrlMgrMon.sv`. With several clock domains the domain goes into the prefix
  too (`<Prefix><Domain>Mon`). Set the template class-name placeholders to these
  (overriding long defaults such as `Monitor` / `CoverageCollector`), and make
  every cross-reference (e.g. the type the env instantiates for `iagt`) use the
  exact same name.
- **Packages / interface / testbench / defines** — snake_case: the `<dut>_`
  prefix + suffix `_tb_pkg` / `_if` / `_tb` / `_tb_defines`. E.g. DUT
  `ctrl_mgr` → `ctrl_mgr_tb_pkg`, `ctrl_mgr_if` (`ctrl_mgr_apb_if` per clock
  domain), `ctrl_mgr_tb`, and `ctrl_mgr_tb_defines.svh` when a cross-scope
  macro is needed.

Because the class file names carry the prefix, the `package` template's
`` `include `` block (fixed text; only `{{PKG_NAME}}` is substituted) **must be
regenerated** to list the actual class files — with their sub-directory paths,
relative to the package file — in include order. The `<Prefix>Sqr` typedef the
template declares after the transaction include stays.

### Input vs output path (single agent template used twice)

A directed platform distinguishes an **input** path and an **output** path: the
env holds `iagt` (drives + monitors DUT inputs) and `oagt` (monitors DUT
outputs), with transaction types `<Prefix>InTxn` / `<Prefix>OutTxn` (the `i` /
`o` reading is in `coding-conventions.md` → "Naming"). There is only **one**
`agent` template, so build both from it:

- `iagt` is **active** (`cfg.drv_en = UVM_ACTIVE`) — keeps `sqr`+`drv`+`mon`.
- `oagt` is **monitor-only** — in it, **delete** the `sqr`/`drv` declarations,
  their `create()` calls, the `is_active = cfg.drv_en;` assignment, and the
  active-only `connect_phase` block (`drv.seq_item_port.connect(...)`). Do **not**
  add `is_active = UVM_PASSIVE`; the output agent simply has no sequencer/driver
  at all.

The two transactions / monitors / agents each get their own file
(`<Prefix>InTxn.sv`, `<Prefix>OutTxn.sv`, …) and their own `` `include `` line.

### Tests (base, scoreboard check, smoke)

- **Base test** (`<Prefix>Test`, from `test__uvm-test`) — builds the env,
  distributes `cfg`, and runs the sequence.
- **Scoreboard-check test** (`<Prefix>ScbTest`, from
  `test__uvm-test-to-verify-scoreboard`), emitted when the scoreboard is
  enabled — extends the base test, sets `cfg.fault_inject_en = 1`, and inverts
  the pass/fail logic: injected faults are expected to raise scoreboard errors,
  and 0 errors means the scoreboard failed to catch them. The fault injector
  must therefore be functional.
- **Smoke test** (`<Prefix>SmokeTest`, from `test__uvm-smoke-test`), always
  emitted — extends the base test and turns the scoreboards, coverage and fault
  injection off, for the bring-up stage in `simulation-flow.md`. The monitors'
  non-empty checks are what make its pass mean something.

### Grouping tests and sequences by verification function

- **Below three test classes, keep `class/` flat.**
- **At three or more, group them**: `<TB_DIR>/class/Test/<Function>/` with one
  sub directory per verification function (e.g. `Test/Reset/`,
  `Test/Throughput/`). Apply the same to sequences — `class/Seq/<Function>/` —
  since sequences usually outgrow tests.
- The grouping directory is **not** part of the class name: `Test/Reset/` holds
  `<Prefix>ResetTest.sv`, and the package includes it as
  `` `include "Test/Reset/<Prefix>ResetTest.sv" ``.

## Output layout

Generated files use two **user-specified** roots: `<TB_DIR>` for testbench
sources (e.g. `tb/`) and `<SIM_DIR>` for the build/run area (e.g. `sim/`). Ask
the user for both. `<Prefix>` is the PascalCase class prefix (e.g. `CtrlMgr`);
`<dut>` is the snake_case DUT name (e.g. `ctrl_mgr`).

Single clock domain, few tests — the flat form:

```text
<TB_DIR>/                          # testbench sources
├── class/                         # everything the package `include`s
│   ├── <dut>_tb_pkg.sv            # the package
│   ├── <Prefix>Config.sv  <Prefix>Txn.sv     # split In/OutTxn if directed
│   ├── <Prefix>Drv.sv  <Prefix>Mon.sv  <Prefix>Agt.sv
│   ├── <Prefix>RefMdl.sv  <Prefix>Scb.sv  <Prefix>ScbFI.sv  <Prefix>Cov.sv
│   ├── <Prefix>Env.sv  <Prefix>Seq.sv  <Prefix>Test.sv
│   ├── <Prefix>SmokeTest.sv       # bring-up test
│   └── <Prefix>ScbTest.sv         # scoreboard-check test, when scb enabled
├── <dut>_tb_defines.svh           # only if cross-scope macros are needed
├── <dut>_if.sv                    # interface (module scope, not in the package)
└── <dut>_tb.sv                    # top module; imports <dut>_tb_pkg
<SIM_DIR>/                         # also the working directory for sim.py
├── src_filelist.txt               # RTL sources
├── tb_file_list.txt               # defines -> interfaces -> package -> testbench
├── regress.txt                    # tests tagged smoke / check / cov
└── sim.py                         # no Makefile and no tcl do-scripts
                                   # (runs create logs/ and cov/ here)
```

Several clock domains and/or three or more tests — per-domain component sets and
grouped tests/sequences:

```text
<TB_DIR>/
├── class/
│   ├── <dut>_tb_pkg.sv            # `include`s every path below, in order
│   ├── <Prefix>Config.sv          # one vif handle per domain
│   ├── <Domain>/                  # one directory per clock domain
│   │   ├── <Prefix><Domain>Txn.sv  (or In/OutTxn)
│   │   ├── <Prefix><Domain>Drv.sv  <Prefix><Domain>Mon.sv
│   │   ├── <Prefix><Domain>Agt.sv  <Prefix><Domain>RefMdl.sv
│   │   ├── <Prefix><Domain>Scb.sv  <Prefix><Domain>ScbFI.sv
│   │   └── <Prefix><Domain>Cov.sv  <Prefix><Domain>Env.sv
│   ├── <Prefix>Env.sv             # integrated env nesting the domain envs
│   ├── Seq/<Function>/<Prefix>*Seq.sv
│   └── Test/<Function>/<Prefix>*Test.sv
├── <dut>_<domain>_if.sv           # one interface per clock domain
└── <dut>_tb.sv
```

Rules:

- The interface files, `<dut>_tb_defines.svh` and `<dut>_tb.sv` are
  module-scope files kept at `<TB_DIR>/` root, outside `class/`, and compiled
  separately from the class package.
- **Compile order** in `tb_file_list.txt`: defines (when present) ->
  interface(s) -> package -> testbench. The interfaces precede the package
  because `Config` references `virtual <dut>_if`.
- `sim.py` runs from `<SIM_DIR>/`, so **the paths inside both file lists are
  relative to `<SIM_DIR>/`** (e.g. `../tb/class/CtrlMgrAgt.sv`). Run artifacts
  also land in `<SIM_DIR>/`.
- The **DUT RTL lives outside** both roots (the user's design tree); reference
  it from `src_filelist.txt` by relative path.

## Interface (template: `interface`)

Several classes reference a virtual interface named by `Config.vif` (default
type `dut_if`) — one such handle **per clock domain**. Use the `interface`
template (`ai-skill/templates/systemverilog/interface.md`) and adapt it to the
DUT's ports. The stock template already provides the contract the other
components rely on:

- **Signals**: `clk`, `rst_n` inputs, a free-running `clk_cnt` timestamp counter,
  and example DUT I/O (`data_in`/`data_out` with `*_vld` qualifiers) — replace
  the example signals with the real DUT ports.
- **Clocking block** `cb` — the driver synchronises with `@vif.cb`.
- **Modports** `drv_mp` (driver), `mon_mp` (monitor) and `dut_mp` (DUT hookup).

The testbench instantiates it as `tb_if(.clk(clk), .rst_n(rst_n))` — once per
clock domain, each with that domain's clock and reset — and connects the DUT
through `dut_mp`. This is the *active* kind of interface; one that observes a
sub-block through `bind` is written differently (`platform-reuse.md`).

## Wiring contract

`Config` carries the switches; the env reads them and conditionally builds/
connects the analysis datapath. **Enable a feature by setting its default in the
generated `Config` class** (e.g. `scb_en = 1`, `cov_en = 1`, `fault_inject_en = 1`,
`ref_latency = <n>`) — the `test`/`testbench` do not turn them on.

- `cfg.drv_en` → agent active/passive.
- `cfg.cov_en` → build `cov`; connect `iagt.ap → cov_sti_fifo → cov.imon_getp`.
- `cfg.scb_en` → build `mdl` + `scb` and their FIFOs:
  - `iagt.ap → mdl_sti_fifo → mdl.imon_getp` and `→ scb_sti_fifo → scb.imon_getp`;
  - `oagt.ap → scb_obs_fifo → scb.omon_getp` (through `fi` when `cfg.fault_inject_en`);
  - `mdl.scb_putp → scb_exp_fifo → scb.mdl_getp` (FIFO depth = `ref_latency`).
- The **integrated** env instead nests sub-environments (`env0`, `env1`) and a
  virtual sequencer whose `sqrN` handles point at `envN.iagt.sqr`.

## Simulation flow (`sim.py`)

Emit **only** the `sim` (Python) flow into `<SIM_DIR>/` as `sim.py`; it is
self-contained and writes `reload.do` itself. The `tcl/*` do-scripts in the
library are optional alternatives and are **not** generated. Next to it go
`src_filelist.txt`, `tb_file_list.txt` (see "Output layout") and `regress.txt`.

Three script constants must be set explicitly (only the first two are template
placeholders):

- `TB_MODULE` — the `<dut>_tb` module name.
- `DEFAULT_TEST` defaults to `BaseTest`, which no template produces. **Set it to
  the actual base test class you generate** (`<Prefix>Test`); `--test` overrides
  it per run.
- `DEFAULT_QUESTA_HOME` defaults to a specific install path. **Set it to the
  QuestaSim install on the target machine**; `--questa-home` overrides it.

`regress.txt` tags the generated tests with the stages they run in:

```text
# test              stages        options
<Prefix>SmokeTest   smoke
<Prefix>Test        check,cov
<Prefix>ScbTest     check         allow-uvm-errors=<Prefix>Scb
```

How the script is run, how a run is judged, and the smoke / check / cov stages
are in `simulation-flow.md`.

## Gotchas and required adaptations

These are not template bugs; they are places where the stock templates assume a
house style you must adapt to. Handle them explicitly when assembling a platform.

- **The single env declares every sub-component handle unconditionally.** The
  `environment__uvm-environment` template names `cov`, `mdl`, `scb`, `fi`
  regardless of the config enables (the enables only gate *construction* and
  connection at run time). So even a "coverage-off / fault-injector-off"
  platform still needs `Cov.sv` and `ScbFI.sv` to *exist* to compile - generate
  them as stubs. To truly drop a component you must hand-edit the env. "Scale
  down" therefore means config flags + stubs, not omitting files.
- **Testbench DUT hookup is a stub.** The `testbench` template emits `u_dut();`
  with no port connections. Wire the DUT's ports yourself (named connections to
  `tb_if.*`). `dut_mp` is only usable if the DUT module was written to take an
  interface/modport; a plain RTL module is connected signal-by-signal.
- **Monitor payload capture is manual.** The stock `monitor` records only
  `timestamp`; there is no placeholder marking where to sample the transaction
  payload. Add the field sampling, and point the `valid`-qualifier placeholder at
  the interface's real `*_vld` signal.
- **The driver's reset wait and the monitor's sample edge must be filled in.**
  Both are left unusable on purpose and still compile; `SKILL.md` → "Sites you
  must fill" lists them and what belongs there.
- **`drive_req` and `sample_txn` are reference stubs.** Prepend a reminder
  comment to each generated body - e.g.
  `//  Reference only - review and adapt to the real protocol manually.` - and
  leave the logic for the user to verify.
- **`ref_latency` also sizes `scb_exp_fifo`, by design.** In `Config` it is the
  expected DUT latency (checked in the scoreboard's `latency_check`), and the
  FIFO only holds expected transactions still waiting for their DUT output: at
  one transaction per clock at most, that is about as many as the latency has
  clocks. A full FIFO only makes the model wait; nothing is lost. The default
  `0` means an unbounded FIFO and a zero-latency expectation - set it to the
  DUT's real latency.
- **The stock `transaction` keeps a `` `uvm_field_* `` registry.** Replace it
  with the `transaction__reload-*` helpers, never keep both
  (`coding-conventions.md` → "Transactions: `do_*` methods, not field
  automation").
- **Hand-written bodies follow the code rules too.** `drive_req`, `sample_txn`,
  `ref_proc` and the coverage bins do not come from the library, so
  `coding-conventions.md` applies to them as much as to the templates.

## Full-platform assembly checklist

0. Read `coding-conventions.md`. If this platform reuses a verified block, or a
   higher-level platform will reuse this one, read `platform-reuse.md` too.
1. Collect the DUT module name and port list, the clock domains and which ports
   belong to each, clock/reset names per domain, whether the class set is
   parameterized, and the optional pieces wanted (coverage, model + scoreboard,
   fault injector; single vs integrated env). See "Clock-domain partitioning".
2. Choose the class prefix, the DUT name and the two output roots (see "Naming
   convention", "Output layout").
3. Fill the `interface` template once per clock domain (see "Interface"). Add
   `<dut>_tb_defines.svh` only for a value both scopes need
   (`coding-conventions.md` → "Parameters shared by the testbench and the
   tests").
4. Fill the class templates in include order into `<TB_DIR>/class/`, keeping
   type and instance names consistent and resolving `{{PARAM_SUFFIX}}`. Build
   both agents of a directed platform from the one `agent` template (see "Input
   vs output path"), emit the tests listed in "Tests", and stub disabled
   components (see "Gotchas").
5. Emit `package` with its regenerated `` `include `` list (see "Naming
   convention"), then `testbench`, wiring the DUT ports to each domain's
   `tb_if.*`.
6. Emit `sim.py`, the two file lists and `regress.txt` into `<SIM_DIR>/`, and
   set the three constants (see "Simulation flow").
7. Verify by running the stages in `simulation-flow.md`: run
   `regress --stage smoke` yourself, then ask the user before
   `regress --stage check`; `cov` only on the user's request.
