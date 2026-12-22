# UVM platform layout

How the templates in `third_party/uvm-snippet/ai-skill/templates/` fit together into one platform: the file set, the
names, the interface the classes assume, and the wiring. How the code inside each file is written is in
`coding-conventions.md`; how the result is run is in `simulation-flow.md`; `platform-reuse.md` applies only when a
verified block is reused.

## File set and components

The class files, in include order. Emitted files carry the DUT prefix (see "Naming convention"):

| File | Template `id` | UVM base | Instance | Role |
| :--- | :--- | :--- | :--- | :--- |
| `Config.sv` | `config` | `uvm_object` | `cfg` | One virtual interface handle per clock domain and the run-time switches; distributed via `uvm_config_db`. |
| `Txn.sv` | `transaction__uvm-transaction` + the four `transaction__reload-*` | `uvm_sequence_item` | — | Fields plus the `do_*` methods; no `` `uvm_field_* `` registry. |
| no file | `sequencer__uvm-sequencer-type-specialization` | `uvm_sequencer #(Txn)` | `sqr` | A typedef in the package, right after the transaction include. Only a sequencer that carries handles is a class with its own `Sqr.sv` (`coding-conventions.md` → "Sequencer"). |
| `Drv.sv` | `driver` | `uvm_driver #(Txn)` | `drv` | Drives through the `drv_mp` modport and `vif.cb`. |
| `Mon.sv` | `monitor` | `uvm_monitor` | `mon` | Samples through the `mon_mp` modport; publishes on `ap`. |
| `Agt.sv` | `agent` | `uvm_agent` | `iagt` / `oagt` | Wraps `sqr`, `drv`, `mon` and `ap`. |
| `RefMdl.sv` | `model` | `uvm_component` | `mdl` | Reference model; `imon_getp` in, `scb_putp` out. |
| `Scb.sv` | `scoreboard` | `uvm_scoreboard` | `scb` | Value, latency and leftover checks; ports `imon_getp`, `omon_getp`, `mdl_getp`. |
| `ScbFI.sv` | `faultinjector` | `uvm_component` | `fi` | Fault injection between the output monitor and the scoreboard; `imp` in, `ap` out. |
| `Cov.sv` | `coverage` | `uvm_component` | `cov` | Functional coverage; `imon_getp` in. |
| `Env.sv` | `environment__uvm-environment` or `environment__uvm-integrated-environment` | `uvm_env` | `env` | The agents, the components above and the FIFOs between them; the integrated form nests other envs. |
| `Seq.sv` | `sequence__uvm-sequence`, `sequence__uvm-virtual-sequence` | `uvm_sequence #(Txn)` | `seq` | Stimulus. |
| `Test.sv` | `test__uvm-test`, `test__uvm-test-to-extend`, `test__uvm-test-to-verify-scoreboard`, `test__uvm-smoke-test` | `uvm_test` | — | See "Tests". |

Around them sit the package (`package`), the top module (`testbench`) and one interface per clock domain (`interface`).

## Clock-domain partitioning

**The clock domain is the primary partitioning boundary.** A DUT whose ports span several clocks is verified as one
domain per clock:

- **One interface per domain.**\
  Named `<dut>_<domain>_if.sv`, each with its own `clk`, `rst_n`, `cb`, `clk_cnt` and modports. A single-clock DUT keeps
  the plain `<dut>_if.sv`.
- **One driver and one monitor per domain.**\
  With an output path, one monitor per direction. Neither ever samples or drives across two clocks; crossing happens in
  the DUT or the reference model.
- **One component set per domain.**\
  It lives in `<TB_DIR>/class/<Domain>/`, with the domain in the class prefix (`<Prefix><Domain>Drv`). The handles
  `iagt` / `oagt` / `imon` / `omon` take no domain prefix.
- **`Config` holds one handle per domain.**\
  Name it `vif_<domain>`; or make one `Config` object per domain when the switches differ too.
- **`uvm_config_db` keys carry the domain name.**\
  For example `set(this, "<domain>_env", "cfg_<domain>", …)`; otherwise two domains setting the same key silently
  overwrite each other.
- **Latency is only meaningful within a domain.**\
  Each `clk_cnt` counts its own clock. A scoreboard across domains either states which domain's `clk_cnt` is the
  reference and converts the other side, or drops `latency_check` and keeps the value check. Say which in the generated
  scoreboard.

## Naming convention

**Every file's base name equals the identifier it defines**, one primary definition per file. A method-only template
(`transaction__reload-*`) goes into the class file it belongs to.

- **Classes are PascalCase.**\
  The DUT prefix plus the role token, which is the file name in "File set and components". Prefix `CtrlMgr` gives class
  `CtrlMgrMon` in `CtrlMgrMon.sv`. Set the class-name placeholders accordingly; several template defaults, such as
  `Monitor` or `CoverageCollector`, are longer than the token.
- **Packages, interfaces, testbench and defines are snake_case.**\
  For example `ctrl_mgr_tb_pkg`, `ctrl_mgr_if` (`ctrl_mgr_apb_if` per clock domain), `ctrl_mgr_tb`,
  `ctrl_mgr_tb_defines.svh`.

### Input and output path

A directed platform has an input path and an output path, per clock domain, with transactions `<Prefix>InTxn` /
`<Prefix>OutTxn` and a monitor, agent and file for each. Both agents come from the one `agent` template:

- `iagt` is active: it keeps `sqr`, `drv` and `mon`, and follows `cfg.drv_en`.
- `oagt` is monitor-only: delete the `sqr` / `drv` declarations, their `create()` and config `set()` calls, the
  `is_active = cfg.drv_en;` assignment and the active-only block in `connect_phase`. Do not add
  `is_active = UVM_PASSIVE`.

Where a template or a rule says `Txn`, the side of the data path decides: the sequence, sequencer, driver, input
monitor, `iagt` and coverage take `InTxn`; the output monitor, `oagt` and the fault injector take `OutTxn`; the
reference model and the scoreboard take both.

### Tests

- **Base test**, `<Prefix>Test`: builds the env, distributes `cfg`, runs the sequence.
- **Smoke test**, `<Prefix>SmokeTest`, always emitted: the base test with scoreboards, coverage and fault injection off.
- **Scoreboard-check test.**\
  `<Prefix>ScbTest`, emitted when the scoreboard is enabled: the base test with `cfg.fault_inject_en = 1`, expected to
  raise scoreboard errors. The fault injector must therefore really corrupt something.

Keep `class/` flat while these three are the only tests. Once there are others, group all tests by verification function
in `class/Test/<Function>/`, and the sequences likewise in `class/Seq/<Function>/`. The directory is not part of the
class name: `` `include "Test/Reset/<Prefix>ResetTest.sv" ``.

## Output layout

`<TB_DIR>` (e.g. `tb/`) holds the sources and `<SIM_DIR>` (e.g. `sim/`) the build area. The DUT RTL lives outside both.

```text
<TB_DIR>/
├── class/                         # everything the package `include`s
│   ├── <dut>_tb_pkg.sv
│   ├── <Prefix>Config.sv  <Prefix>Env.sv  …        # flat for one clock domain
│   ├── <Domain>/<Prefix><Domain>*.sv               # several domains: one directory each,
│   │                                               #   with <Prefix>Env.sv nesting the domain envs
│   ├── Seq/<Function>/<Prefix>*Seq.sv              # only once grouped, see "Tests"
│   └── Test/<Function>/<Prefix>*Test.sv
├── <dut>_tb_defines.svh           # only for preprocessor macros
├── <dut>_if.sv                    # or one <dut>_<domain>_if.sv per clock domain
└── <dut>_tb.sv
<SIM_DIR>/                         # working directory of sim.py; logs/ and cov/ land here
├── src_filelist.txt               # RTL sources
├── tb_file_list.txt               # defines (when present) -> interfaces -> package -> testbench
├── regress.txt                    # tests tagged smoke / check / cov
└── sim.py
```

- The interfaces, defines and testbench are module scope, so they stay outside `class/` and are compiled separately.
  The interfaces precede the package because `Config` declares `virtual <dut>_if`.
- Paths in both file lists are relative to `<SIM_DIR>`, e.g. `../tb/class/ctrl_mgr_tb_pkg.sv`. The package's
  `` `include `` paths are relative to the package file.

## Interface

Fill the `interface` template once per clock domain and replace its example I/O with that domain's DUT ports. Keep what
the other components rely on:

- `clk` and `rst_n` inputs, and the free-running `clk_cnt` that monitors use as a timestamp;
- the clocking block `cb`, which the driver synchronizes with;
- the modports `drv_mp`, `mon_mp` and `dut_mp`.

This is the active kind of interface; one that observes a sub-block through `bind` is written differently
(`platform-reuse.md`).

## Package and testbench

- **Package**\
  The `package` template's `` `include `` block is fixed text: regenerate it to name the actual class files, in include
  order and with their sub-directory paths. Keep the `<Prefix>Sqr` typedef unless the class set is parameterized. Emit
  one `<dut>_tb_pkg`; only a block that a higher-level platform reuses is split into three packages
  (`platform-reuse.md`).
- **Testbench**\
  Instantiate one `tb_if` per clock domain with that domain's clock and reset, set each `Config` handle, and import the
  package that holds the tests. The template leaves `u_dut()` empty: connect the DUT port by port to `tb_if.*`, since
  `dut_mp` only serves a DUT written to take a modport.
- **Defines**\
  Add `<dut>_tb_defines.svh` only for a value the preprocessor needs (`coding-conventions.md` → "Parameters shared
  by the testbench and the tests").

## Wiring contract

The env reads its switches from `Config` and builds and connects accordingly. Enable a feature by its default in the
generated `Config` class, not in the test or testbench:

- `cfg.drv_en` → input agent active or passive.
- `cfg.cov_en` → `cov`, fed by `iagt.ap → cov_sti_fifo → cov.imon_getp`.
- `cfg.scb_en` → `mdl`, `scb` and their FIFOs:
    - `iagt.ap → mdl_sti_fifo → mdl.imon_getp` and `iagt.ap → scb_sti_fifo → scb.imon_getp`;
    - `oagt.ap → scb_obs_fifo → scb.omon_getp`, through `fi` when `cfg.fault_inject_en` is set;
    - `mdl.scb_putp → scb_exp_fifo → scb.mdl_getp`.
- `cfg.ref_latency` → the DUT latency in clocks, see "Gotchas".

The integrated env instead nests `env0` / `env1` and a virtual sequencer whose `sqrN` handles point at `envN.iagt.sqr`.

## Simulation flow files

Emit `sim.py` from the `sim` template, not the `tcl/*` do-scripts, plus the two file lists and `regress.txt`. Set three
constants in the script:

- `TB_MODULE`: the `<dut>_tb` module name.
- `DEFAULT_TEST`: `<Prefix>Test`. Its stock value `BaseTest` matches no generated class.
- `DEFAULT_QUESTA_HOME`: the QuestaSim installation on the target machine.

In `regress.txt`, tag the smoke test `smoke`, the base test `check,cov` and the scoreboard-check test `check` with
`allow-uvm-errors=<Prefix>Scb`; the format is in `simulation-flow.md` → "Regression".

## Gotchas

- **The single env declares every component handle.**\
  It names `cov`, `mdl`, `scb` and `fi` whatever the switches say, so those classes must exist to compile. Generate the
  disabled ones as stubs; to really drop one, edit the env by hand.
- **The bodies of `drive_req` and `sample_txn` are yours to write.**\
  The stock monitor records only `timestamp`, and the stock `drive_req` is empty. Write them for the DUT's protocol and
  put this comment above each: `//  Reference only - review and adapt to the real protocol manually.`
- **`ref_latency` also sizes `scb_exp_fifo`, by design.**\
  The FIFO only holds expected transactions waiting for their DUT output: at one transaction per clock at most, about
  as many as the latency has clocks. A full FIFO only makes the model wait. The default `0` means an unbounded FIFO and
  a zero-latency expectation, so set the DUT's real latency.
