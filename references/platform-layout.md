# UVM platform layout

This reference describes how the individual templates in
`third_party/uvm-snippet/ai-skill/templates/` fit together into one coherent UVM
verification platform: the file set, the naming convention, the interface the
class templates assume, and how the components are wired. Read it before
generating a **full platform**; for a single component you usually only need the
one template plus this file's naming notes.

Code-level rules — member access, 4-state comparison, transaction `do_*`
methods, scoreboard comparison, sequencer form, the `i` / `o` direction prefix —
live in `coding-conventions.md`. Read both: this file says what to emit, that
one says how the contents must be written.

## Canonical file set and include order

`ultisnips/systemverilog/package.snippets` (template `package`) fixes the
platform's file set and the order in which the class files are compiled/included:

```
Config.sv   Txn.sv   Drv.sv   Mon.sv   Agt.sv
RefMdl.sv   Scb.sv   ScbFI.sv Cov.sv   Env.sv   Seq.sv   Test.sv
```

There is **no `Sqr.sv`**: the sequencer is a typedef the package declares itself,
immediately after `` `include "Txn.sv" `` (see `coding-conventions.md` →
"Sequencer: type specialization by default").

The names above (`Config.sv`, `Txn.sv`, …) are the **canonical role tokens** from
the stock `package` snippet. Emitted files carry the DUT prefix
(`<Prefix>Config.sv`, …) and the package regenerates its `` `include `` list to
match (see Naming convention). Around these classes sit the package
(`<dut>_tb_pkg`, template `package` — three packages instead when a
higher-level platform reuses the block; see "Package split"), the top module
(`<dut>_tb`, template `testbench`), and the DUT interface (`<dut>_if`, or
`<dut>_<domain>_if` once there is more than one clock domain, template
`interface`) shared by config/driver/monitor/testbench.

## Package split

A block verified on its own keeps **one package**, `<dut>_tb_pkg`. A block that
a higher-level platform reuses splits its class set across **three packages**,
so the upper platform can take what the block already has — either its whole
`Env`, or only its agent — by importing the layer it needs.

### When to split

- **Nothing above reuses the block** — the single `<dut>_tb_pkg`. This is the
  default, including for the top module of a design.
- **A higher-level platform reuses it** (or is planned to) — split that block
  into the three packages below. The upper platform itself follows the same
  rule: unless something reuses *it*, it keeps a single `<top>_tb_pkg` that
  imports the reused block's packages.

Splitting later is mechanical: divide the `` `include `` lines between three
package files, add the `import` lines, split the file list. The class files
themselves do not change, so a block can start with one package and be split
the day something reuses it.

Reuse means **importing the package, never `` `include ``-ing the files again**.
Including them would compile the same classes into a second package:
`sub_a_agent_pkg::SubATxn` and `top_tb_pkg::SubATxn` are then two
incompatible types, their TLM ports cannot connect, and the factory holds two
registrations under one name.

### What goes where

| Package | Holds | Imported by |
|---------|-------|-------------|
| `<dut>_agent_pkg` | `Config`, `Txn`, the `Sqr` typedef, `Drv`, `Mon`, `Agt`, and the base sequences (`Seq`) | an upper platform that borrows only the agent; this block's own env package |
| `<dut>_env_pkg` | `RefMdl`, `Scb`, `ScbFI`, `Cov`, `Env`, and the virtual sequences (plus a virtual sequencer class, when there is one) | an upper platform that instantiates the whole `Env` |
| `<dut>_test_pkg` | `Test`, `ScbTest` | only this block's own testbench |

`Config` lives in the agent package because the driver and monitor need it; the
env package gets it by importing the agent package. **Base sequences follow the
agent** — they only
need `Txn` — while **virtual sequences follow the env**, since they address the
env's sequencer handles.

All three come from the same `package` template: its `` `include `` block is
regenerated for the actual file set in any case, so the split needs no new
template. Only the agent package carries the `<Prefix>Sqr` typedef.

**The split changes no file placement.** The three package files sit side by
side in `<TB_DIR>/class/`, and every class file stays where "Output layout" puts
it — per-domain sub directories, grouped `Test/` and `Seq/` directories and all.
Only the `` `include `` lines are divided between the three.

Tests are a package of their own so that an upper platform never drags them in:
a unit's `Test` assumes it *is* `uvm_test_top` (it reads `cfg` from the root
path, builds the env, sets the drain time), so having it in the factory of a
platform where it cannot work is a trap, not a convenience.

### Every consumer imports directly what it uses

No package re-exports another. Each package, and the top module, imports every
package whose names it actually uses:

```systemverilog
package sub_a_env_pkg;
    import uvm_pkg::*;
    import sub_a_agent_pkg::*;      // Txn, Config, Agt …
    `include "SubARefMdl.sv"
    …
endpackage

package sub_a_test_pkg;
    import uvm_pkg::*;
    import sub_a_agent_pkg::*;      // both, directly
    import sub_a_env_pkg::*;
    `include "SubATest.sv"
endpackage
```

**Do not try to build a facade with `export sub_a_agent_pkg::*`.** A wildcard
import is resolved on demand: a name is imported into a scope only where that
scope refers to it, and a wildcard `export` can only pass on what was in fact
imported. So a middle package re-exports exactly those names its own code
happens to use, and nothing else — which makes what an importer can see depend
on an implementation detail of the package in between.

Measured on QuestaSim 2026.2 with the video example: with
`import` + `export` of the agent package in the env package, a test package that
imported only the env package could see `VideoConfig` (the env classes use it)
but not `FrameConfig`, `FrameDataBaseSeq` or the shared parameters (they do
not). Adding one `localparam int UNUSED_W = VIDEO_DATA_WIDTH;` to the env
package made exactly those two parameters visible downstream — proof that the
re-export tracks use, not declaration. Importing both packages directly compiles
and runs with no `export` anywhere.

If a real facade is ever wanted, export names one by one
(`export sub_a_agent_pkg::SubATxn;`): an explicit export does not depend on use.
The cost is a hand-maintained list, which is why the rule above is to import
directly instead.

**The top module imports the test package even though it names nothing from
it.** `run_test` resolves the test by string, so the package has to be part of
elaboration for the factory to hold its registrations. Leaving the import out
compiles cleanly and then fails at time 0 with
`UVM_FATAL [INVTST] Requested test from command line +UVM_TESTNAME=… not found`
— verified by removing it.

The upper platform then composes the reused envs with
`environment__uvm-integrated-environment` — it nests `env0` / `env1` and points a
virtual sequencer's `sqrN` at `envN.iagt.sqr`, which is exactly what reuse of a
whole env looks like.

### Constraints that reuse adds

- **The class prefix must be unique across the whole project.** Classes from
  several blocks now live in one simulation; a repeated `<Prefix>` collides in
  the factory.
- **Package-scope parameters must carry the block prefix**
  (`SUB_A_DATA_WIDTH`). If two wildcard-imported packages both declare
  `DATA_WIDTH`, referring to that name is a compile error, not a silent pick.
- **`uvm_config_db` keys carry the block name as well as the clock domain.**
  Two blocks each setting a plain `"cfg"` would overwrite each other.
- **A reused block's class names are frozen.** File base name equals class name,
  so renaming one is a breaking change for every platform that imports it.

## Observing a sub-block with `bind`

When the DUT contains a block that was verified on its own, that block's ports
are internal wires of the DUT: upstream RTL drives them, not the testbench. The
upper testbench reaches them with `bind`, which places an interface *inside* the
sub-block instance, wired to signals of that scope.

**An interface used with `bind` must declare every signal as an `input` port.**
Those ports are the only way the bind can connect it to the sub-block's signals,
and an interface whose signals all arrive as inputs drives nothing, so it cannot
fight the RTL that already drives those wires.

### The bound interface is all inputs

```systemverilog
interface sub_if #(
    parameter int unsigned DATA_WIDTH = 16)
(
    input logic clk,
    input logic rst_n,

    //  DUT signals: input ports only
    input logic                     data_vld,
    input logic [DATA_WIDTH - 1: 0] data);

    modport mon_mp (
        input clk,
        input rst_n,
        input data_vld,
        input data);
endinterface
```

Every signal is an `input` port. There is no clocking block, no internal
variable and no declaration initializer, so nothing inside the interface is ever
driven and it cannot conflict with the RTL that drives the same wire. Only a
`mon_mp` modport is needed; nothing drives through it.

### The bind statement belongs to the upper testbench

```systemverilog
bind u_dut.u_sub sub_if #(
    .DATA_WIDTH (SUB_DATA_WIDTH))
tb_sub_if (
    .clk      (clk),
    .rst_n    (rst_n),
    .data_vld (proc_vld),
    .data     (proc_data));
```

- **The port connections name signals of the target scope** (`u_sub` here), not
  of the testbench, and they may be internal signals as well as ports. Taking
  `clk` and `rst_n` from that scope puts the interface, and its monitor, in the
  sub-block's clock domain without further work. Pass parameter values that are
  visible from that scope too, typically the sub-block's own parameters.
- **Target an instance path** (`u_dut.u_sub`) to observe one instance, or a
  module name to place one interface in every instance of that module. Each
  instance then gets its own interface, so the testbench fetches each by its own
  path.
- The statement lives in the upper testbench file, never in the sub-block's
  sources: the sub-block's RTL and verification files stay untouched.

### The testbench hands the handle to the config

```systemverilog
sub_cfg.vif = u_dut.u_sub.tb_sub_if;
```

The bound instance is reached by its hierarchical path, the same way the
testbench would set a `vif` it instantiated itself. No `uvm_config_db`
registration from inside the DUT is needed.

### A reused env runs passive

Set `sub_cfg.drv_en = UVM_PASSIVE` before distributing the config. The
sub-block's input agent then builds only its monitor, while its scoreboard keeps
comparing `iagt` against `oagt` — the sub-block is checked in place, inside the
larger design.

### The stock interface template is not one to bind

The `interface` template is the *active* kind: its DUT signals are internal
variables driven through the `cb` clocking block, and only `clk` / `rst_n` are
ports. A bind cannot reach those variables, so bound into a sub-block it would
observe nothing — and its clocking-block outputs would be a second driver on
the same wires. Do not bind it; write an all-input interface like `sub_if`
above for the signals to observe, and point the monitor that reads them at that
interface.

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
| `Test.sv`    | `test__uvm-test` (+ `test__uvm-test-to-extend`, `test__uvm-test-to-verify-scoreboard`) | `Test` | `uvm_test` | — | Builds `env`, distributes `cfg`, starts `Seq` on `env.iagt.sqr`. |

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
  and carry the domain in the class prefix (`<Prefix><Domain>Drv`, …). The
  package `` `include ``s them by path (see "Output layout").
- **`Config` holds one virtual interface handle per domain** (`vif_<domain>`),
  or one `Config` object per domain when the enables differ per domain too.
- **`uvm_config_db` keys carry the domain name** — `set(this, "<domain>_env",
  "cfg_<domain>", …)`. Without that, two domains setting the same key silently
  overwrite each other.
- **The `iagt` / `oagt` / `imon` / `omon` handles take no domain prefix.** They
  are unique inside their own env subtree; the domain is already in the class
  name and the directory (`coding-conventions.md` → "Naming").
- **`clk_cnt` is per domain, so latency is only meaningful within a domain.**
  The counters are not co-sourced and do not tick at the same rate. A
  scoreboard that checks latency across domains must state which domain's
  `clk_cnt` is the reference and convert the other side, or drop
  `latency_check` and keep the value check only. Say which, explicitly, in the
  generated scoreboard.

## Naming convention

**Every file's base name (before `.sv`) must equal the identifier it defines.**
This keeps the package `` `include `` list, the UVM factory type names, and the
files lined up one-to-one, and implies **one primary definition per file**.

Two casing styles, by scope:

- **Classes** — PascalCase: a user-chosen DUT prefix + the canonical role token
  (`Config`, `Txn`, `Sqr`, `Drv`, `Mon`, `Agt`, `RefMdl`, `Scb`, `ScbFI`, `Cov`,
  `Env`, `Seq`, `Test`). E.g. prefix `CtrlMgr` → class `CtrlMgrMon` in file
  `CtrlMgrMon.sv`. `<Prefix>Sqr` is the exception: as a typedef it has no file
  (see the include-order note above). With several clock domains the domain goes
  into the prefix too (`<Prefix><Domain>Mon`), never into the `iagt` / `imon`
  handle names. Set the template class-name placeholders to these (overriding
  the templates' long defaults such as `Monitor` / `CoverageCollector`), and make
  every cross-reference (e.g. the type the env instantiates for `iagt`) use the
  exact same name.
- **Packages / interface / testbench / defines** — snake_case: the `<dut>_`
  prefix + suffix `_tb_pkg` (or `_agent_pkg` / `_env_pkg` / `_test_pkg` for a
  split block) / `_if` / `_tb` / `_tb_defines`. E.g. DUT `ctrl_mgr` →
  `ctrl_mgr_tb_pkg`, `ctrl_mgr_if`, `ctrl_mgr_tb` in the
  matching `.sv` files, and `ctrl_mgr_tb_defines.svh` when a cross-scope macro
  is needed. Per clock domain, the interface becomes
  `<dut>_<domain>_if` (e.g. `ctrl_mgr_apb_if`).

Because the class file names now carry the prefix, the `package` template's
`` `include `` block (fixed text; only `{{PKG_NAME}}` is substituted) **must be
regenerated** to list your actual class file names — with their sub-directory
paths, relative to the package file — in include order. The `<Prefix>Sqr`
typedef the template declares after the transaction include stays.

The rule applies to files that define a class/package/interface/module; a
method-only snippet (e.g. the `transaction__reload-*` helpers) is inserted into
the relevant class file, not given a file of its own.

### Input vs output path (single agent template used twice)

A directed platform distinguishes an **input** path and an **output** path: the
env holds `iagt` (drives + monitors DUT inputs) and `oagt` (monitors DUT
outputs), with transaction types `<Prefix>InTxn` / `<Prefix>OutTxn`. The leading
`i` / `o` is relative to the **DUT port direction**, and carries no underscore —
it is spelled like the `imon_getp` / `omon_getp` ports the components already
use (`coding-conventions.md` → "Naming"). There is only **one** `agent`
template, so build both from it:

- `iagt` is **active** (`cfg.drv_en = UVM_ACTIVE`) — keeps `sqr`+`drv`+`mon`.
- `oagt` is **monitor-only** — in it, **delete** the `sqr`/`drv` declarations,
  their `create()` calls, the `is_active = cfg.drv_en;` assignment, and the
  active-only `connect_phase` block (`drv.seq_item_port.connect(...)`). Do **not**
  add `is_active = UVM_PASSIVE`; the output agent simply has no sequencer/driver
  at all.

Because one file holds one class, the two transactions / monitors / agents each
get their **own file** (`<Prefix>InTxn.sv`, `<Prefix>OutTxn.sv`,
`<Prefix>InMon.sv`, `<Prefix>OutMon.sv`, `<Prefix>InAgt.sv`, `<Prefix>OutAgt.sv`)
with its own `` `include `` line.

### Tests (base, scoreboard check, smoke)

The `test__uvm-test` template is the **base test** (`<Prefix>Test`) - it builds
the env, distributes `cfg`, and runs the sequence. When the scoreboard is
enabled, **also** emit a **scoreboard-verification test** (`<Prefix>ScbTest`, its
own file) from `test__uvm-test-to-verify-scoreboard`: it `extends` the base test,
sets `cfg.fault_inject_en = 1` in `build_phase`, and inverts the pass/fail logic
so that injecting faults is expected to raise scoreboard errors (0 errors = the
scoreboard failed to catch them). This confirms the scoreboard actually detects
mismatches, so the fault injector must be functional for that test.

Always emit a **smoke test** (`<Prefix>SmokeTest`, its own file) from
`test__uvm-smoke-test` as well: it extends the base test and turns the
scoreboards, coverage and fault injection off, for the bring-up stage in
`simulation-flow.md`. Nothing else in it is needed — the monitors' non-empty
checks are what make its pass mean something.

### Grouping tests and sequences by verification function

Once a platform grows past a handful of tests, `class/` stops being readable:

- **Below three test classes, keep `class/` flat.** Do not build a directory
  tree for one base test and one scoreboard check.
- **At three or more, group them**: `<TB_DIR>/class/Test/<Function>/` with one
  sub directory per verification function (e.g. `Test/Reset/`,
  `Test/Throughput/`). Apply the same to sequences — `class/Seq/<Function>/` —
  since sequences usually outgrow tests.
- **Include paths are relative to the package file**, so a grouped file is
  `` `include "Test/Reset/<Prefix>ResetTest.sv" ``. The include list is plain
  text and takes a path without any other change; get the relative prefix right
  or the platform does not compile.
- File base names still equal the class they define, and the grouping directory
  is **not** part of the class name.

## Output layout

Generated files use two **user-specified** roots: `<TB_DIR>` for testbench
sources (e.g. `tb/`) and `<SIM_DIR>` for the build/run area (e.g. `sim/`). Ask
the user for both.

`<Prefix>` is the PascalCase class prefix (e.g. `CtrlMgr`); `<dut>` is the
snake_case DUT name (e.g. `ctrl_mgr`). Every file base name equals what it defines.

Single clock domain, few tests — the flat form:

```
<TB_DIR>/                          # testbench sources
├── class/                         # everything the package `include`s
│   ├── <dut>_tb_pkg.sv            # the package (three when the block is reused)
│   ├── <Prefix>Config.sv  <Prefix>Txn.sv     # split In/OutTxn if directed
│   ├── <Prefix>Drv.sv  <Prefix>Mon.sv  <Prefix>Agt.sv
│   ├── <Prefix>RefMdl.sv  <Prefix>Scb.sv  <Prefix>ScbFI.sv  <Prefix>Cov.sv
│   ├── <Prefix>Env.sv  <Prefix>Seq.sv  <Prefix>Test.sv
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

```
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

- **Each file's base name equals the class/package/interface/module it defines**
  (see Naming convention). So the `package` `` `include `` block is regenerated
  to list the actual `<Prefix>*.sv` files, in include order.
- **No `<Prefix>Sqr.sv`** in either form — the sequencer typedef is declared in
  the package. Emit that file only for an extended sequencer class
  (`coding-conventions.md` → "Sequencer: type specialization by default").
- The interface files, `<dut>_tb_defines.svh` and `<dut>_tb.sv` are
  module-scope files kept at `<TB_DIR>/` root (outside `class/`) and compiled
  separately from the class package.
- **Compile order** (as listed in `tb_file_list.txt`): defines -> interface(s)
  -> package -> testbench; a split block's packages go agent -> env -> test.
  The interfaces must precede the package because `Config` references
  `virtual <dut>_if` (one handle per clock domain); the defines file, when
  present, precedes everything. A reused block's packages precede the ones
  that import them.
- **Grouping directories carry no meaning for names**: `Test/Reset/` holds
  `<Prefix>ResetTest.sv` defining `<Prefix>ResetTest`, not `Reset<Prefix>Test`.
- `sim.py` runs from `<SIM_DIR>/`, so it finds `src_filelist.txt` /
  `tb_file_list.txt` there and **the paths inside those lists are relative to
  `<SIM_DIR>/`** (e.g. `../tb/class/CtrlMgrAgt.sv`). Run artifacts (`work/`, logs,
  coverage db) also land in `<SIM_DIR>/`.
- **A reusable unit gets one file list per package**, so an upper platform picks
  the layer it needs by nesting `-f` (QuestaSim reads a `-f` inside a file list):

  ```text
  # top's tb_file_list.txt
  -f ../../sub_a/tb/sub_a_env_file_list.txt     # whole env (pulls in its agent list)
  -f ../../sub_b/tb/sub_b_agent_file_list.txt   # agent only
  ../tb/top_if.sv
  ../tb/class/top_tb_pkg.sv
  ../tb/top_tb.sv
  ```

  A block's interface belongs to its agent list — the agent needs the
  `virtual <dut>_if` type. Its `<dut>_tb.sv` and test package appear **only** in
  its own `<SIM_DIR>`. A file must appear in exactly one list, or it is compiled
  twice.
- The **DUT RTL lives outside** both roots (the user's design tree); reference it
  from `src_filelist.txt` by relative path.
- **Do not emit the `tcl/*` do-scripts.** `sim.py` is the only build flow
  written to `<SIM_DIR>/`; the `tcl` templates remain in the library as optional
  alternatives.

## Interface (template: `interface`)

Several classes reference a virtual interface named by `Config.vif` (default
type `dut_if`) — one such handle **per clock domain** (see "Clock-domain
partitioning"). Use the `interface` template
(`ai-skill/templates/systemverilog/interface.md`) and adapt it to the DUT's ports. The
stock template already provides the contract the other components rely on:

- **Signals**: `clk`, `rst_n` inputs, a free-running `clk_cnt` timestamp counter,
  and example DUT I/O (`data_in`/`data_out` with `*_vld` qualifiers) — replace
  the example signals with the real DUT ports.
- **Clocking block** `cb` — the driver synchronises with `@vif.cb`.
- **Modports** `drv_mp` (driver), `mon_mp` (monitor) and `dut_mp` (DUT hookup).

The testbench instantiates it as `tb_if(.clk(clk), .rst_n(rst_n))` — once per
clock domain, each with that domain's clock and reset — and connects the DUT
through `dut_mp`. Note the stock monitor samples on a `valid` qualifier
placeholder — point it at the interface's actual `*_vld` signal when filling it,
and keep every `@` wait inside the component on that one domain's `clk`/`cb`.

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
self-contained (it embeds its own run/`do` logic and writes `reload.do` itself).
The `tcl/*` do-scripts in the library are optional alternatives and are **not**
generated. Next to it go `src_filelist.txt` (RTL), `tb_file_list.txt` (defines,
when present, then the interfaces, the package and the testbench) and
`regress.txt`, the test list for the regression stages.

Three script constants are placeholders you must set explicitly (only the first
two are template placeholders):

- `TB_MODULE` — the `<dut>_tb` module name.
- `DEFAULT_TEST` defaults to `BaseTest`, which no template produces. **Set it to
  the actual base test class you generate** (`<Prefix>Test`); `--test` overrides
  it per run.
- `DEFAULT_QUESTA_HOME` defaults to a specific install path. **Set it to the
  QuestaSim install on the target machine**; `--questa-home` overrides it.

`regress.txt` tags the generated tests with the stages they run in — the smoke
test `smoke`, the base test `check,cov`, the scoreboard-check test `check` with
`allow-uvm-errors`:

```text
# test              stages        options
<Prefix>SmokeTest   smoke
<Prefix>Test        check,cov
<Prefix>ScbTest     check         allow-uvm-errors
```

How the script is run, how a run is judged, and the smoke / check / cov stages
are in `simulation-flow.md`.

### Parameters shared by the testbench and the tests

The testbench is module scope and the tests are class scope, so a value both
need has to come from one place:

- **Default to the package.** Declare it as a `parameter` or `typedef` in
  `<dut>_tb_pkg` (in the agent package, for a split block); the testbench gets it
  by importing that package, the classes by being inside or importing it. Typed
  and scoped; in a block that is reused, prefix the name with the block (see
  "Constraints that reuse adds") so two imported packages cannot collide on it.
- **A macro only when the package cannot serve.** That is the narrow case of a
  value needed *before* or *outside* the package — a port width in the
  testbench's own wire declarations, or an interface parameter. Put those, and
  only those, in `<dut>_tb_defines.svh`: an `` `ifndef ``-guarded file at
  `<TB_DIR>/` root, listed **first** in `tb_file_list.txt`, before the
  interfaces.
- Do not duplicate a literal between the testbench and a class. If the same
  number appears in both, one of the two forms above is missing.
- There is no template for the defines file; write it directly (guard, one
  `` `define `` per value, `` `endif `` naming the guard). Nothing else belongs
  in it.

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
  the interface's real `*_vld` signal and the sample edge at `vif.clk`.
- **`drive_req` and `sample_txn` are reference stubs.** The driver's `drive_req`
  task and the monitor's `sample_txn` task are illustrative only. Prepend a
  reminder comment to each generated body - e.g.
  `//  Reference only - review and adapt to the real protocol manually.` - and
  leave the logic for the user to verify.
- **`ref_latency` is overloaded.** In `Config` it is both the expected DUT
  latency (checked in the scoreboard's `latency_check`) and the depth of
  `scb_exp_fifo`. The default `0` means an unbounded FIFO and a zero-latency
  expectation - set it to the DUT's real latency.
- **Transaction: `do_*` helpers replace field automation.** The stock
  `transaction` template registers its fields with `` `uvm_field_* ``, which
  would provide `do_copy`/`do_compare`/`convert2string`/`do_print` implicitly.
  **Do not keep that registry.** Delete it and fill the four
  `transaction__reload-*` helper templates instead — explicit methods, no
  run-time field automation. The two are mutually exclusive: keeping both
  double-implements copy/compare/print. See `coding-conventions.md` →
  "Transactions: `do_*` methods, not field automation", and the scoreboard rule
  that depends on it.
- **Monitor and driver bodies must respect the code rules.** `drive_req`,
  `sample_txn`, `ref_proc` and the coverage bins are written by hand, so the
  4-state comparison rule and the public-member rule apply to them, not just to
  the templates (`coding-conventions.md`).

## Full-platform assembly checklist

0. Read `coding-conventions.md` — it governs every line written below. Settle
   two things (see "Package split"): whether this platform reuses a verified
   block's agent or whole env — if so it imports that block's `<dut>_agent_pkg`
   or `<dut>_env_pkg` instead of including its files — and whether a
   higher-level platform will reuse *this* block, which is the only case that
   splits its own package in three.
1. Collect: DUT module name + port list, **the clock domains and which ports
   belong to each**, clock/reset names per domain, whether the class set is
   parameterized, and which optional pieces are wanted (coverage, model +
   scoreboard, fault injector; single vs integrated env). One interface,
   driver and monitor per domain (see "Clock-domain partitioning"). Remember
   disabled components still need stub files (see Gotchas).
2. Choose the class prefix (PascalCase, e.g. `CtrlMgr`) and DUT name (snake_case,
   e.g. `ctrl_mgr`), and the two output roots `<TB_DIR>`/`<SIM_DIR>`. File base
   names equal what they define (see Naming convention / Output layout).
3. Fill the `interface` template with the DUT ports (see the interface
   section) — once per clock domain, to `<TB_DIR>/<dut>_<domain>_if.sv`, or
   `<TB_DIR>/<dut>_if.sv` for a single-domain DUT. Add
   `<TB_DIR>/<dut>_tb_defines.svh` only if a value must cross module and class
   scope (see "Parameters shared by the testbench and the tests").
4. Fill the class templates in include order into `<TB_DIR>/class/` (4-space
   indent, one directory per clock domain, tests/sequences grouped once there
   are three or more), keeping type/instance names consistent; resolve
   `{{PARAM_SUFFIX}}` from whether the class is parameterized. Emit the smoke
   test next to the base test (and the scoreboard-check test, when the
   scoreboard is enabled). The transaction
   gets `do_*` methods and no field registry; the sequencer is a typedef, not a
   file. For a directed platform, build both
   agents from the one `agent` template (active `iagt`; monitor-only `oagt` with
   `sqr`/`drv` removed). When the scoreboard is enabled, also emit a
   scoreboard-check test (`<Prefix>ScbTest`) from
   `test__uvm-test-to-verify-scoreboard` (see Tests).
5. Emit `package` (`<dut>_tb_pkg` in `<TB_DIR>/class/`) - regenerate its
   `` `include `` list to name your actual `<Prefix>*.sv` files, with their
   sub-directory paths, in include order, and keep the `<Prefix>Sqr` typedef
   after the transaction include. For a block that is reused above, emit the
   three packages instead (`<dut>_agent_pkg`, `<dut>_env_pkg`,
   `<dut>_test_pkg`, the typedef in the agent package), each importing directly
   the packages it uses. Import (never `` `include ``) any reused block's
   packages. Then emit `testbench` (`<dut>_tb` at `<TB_DIR>/`), wiring the DUT
   ports to each domain's `tb_if.*`.
6. Emit `sim.py` (no `tcl` do-scripts) and `src_filelist.txt` /
   `tb_file_list.txt` in `<SIM_DIR>/` (list paths relative to it; defines
   first when present, then every interface, then the package, then the
   testbench); set `TB_MODULE`, `DEFAULT_TEST` to `<Prefix>Test` and
   `DEFAULT_QUESTA_HOME` to the target QuestaSim install (see Simulation flow).
   Write `regress.txt` tagging the smoke, base and scoreboard-check tests. A
   reusable unit also gets one file list per package, and an upper platform
   nests them with `-f` instead of repeating their paths.
7. Verify by running the stages in `simulation-flow.md`: run
   `regress --stage smoke` yourself, then ask the user before
   `regress --stage check`; `cov` only on the user's request.
