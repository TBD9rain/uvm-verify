---
name: uvm-verify
description: >-
  Scaffold a UVM (Universal Verification Methodology) SystemVerilog verification
  platform from a curated template library. Use this whenever the user wants to
  build, set up, generate, or bring up a UVM testbench, verification environment,
  or any UVM component - agent, driver, monitor, sequencer, sequence, transaction/
  sequence_item, config, reference model, scoreboard, coverage collector, fault
  injector, env, test, package, or top testbench module - for a DUT, and also when
  they ask for a QuestaSim UVM simulation script or do-script. Trigger it even if
  the user does not say "skill" or "template": phrases like "write a UVM driver for
  this interface", "set up a testbench for my ALU", "create the UVM env", or
  "scaffold verification for this RTL" should all use it.
---

# UVM platform builder

This skill generates UVM SystemVerilog code from an AI-friendly template library
that lives in the `third_party/uvm-snippet` submodule. It works in two modes:

- **Full platform** - build a complete environment for a DUT (interface, config,
  transaction, sequencer, driver, monitor, agent, reference model, scoreboard,
  fault injector, coverage, env, sequence, test, package, top testbench, plus a
  QuestaSim simulation script and file lists).
- **Single component** - generate one component on demand.

Both modes are governed by `references/coding-conventions.md` - the code rules
for everything this skill writes (member access, 4-state comparison,
transaction `do_*` methods, scoreboard comparison, sequencer form, the `i` / `o`
direction prefix). Read it before emitting SystemVerilog in either mode; the
rules override a stock template's own habits, so a filled template gets adapted
to them rather than copied verbatim.

## A complete reference platform to imitate

A fully worked platform built from these templates lives in the
`third_party/digital-verify` submodule, at
`third_party/digital-verify/example/video`. It verifies a video-stream DUT and
is the best concrete illustration of a "full platform" — read it before or
alongside building one, and imitate its structure rather than inventing your own.

- Its `example/video/README.md` explains the architecture, the shared
  interface/config, per-domain component sets, config-driven feature enables, and
  the naming/`include`-order conventions — the same conventions
  `references/platform-layout.md` specifies, shown in practice.
- It goes one step beyond the minimal single-agent layout: the DUT is split into
  **two independent verification domains** (`FrameData` for pixel content/latency
  and `FrameRowCtrl` for row/sync timing), each a self-contained component set
  under `tb/class/<Domain>/`, all sharing one `video_if` and one `VideoConfig`.
  Use it as the model when a DUT needs more than one domain on the same clock;
  a DUT with several *clocks* gets one interface per clock instead
  (`platform-layout.md` → "Clock-domain partitioning").
- Its `example/video/sim/` uses the `sim.py` script and file lists that this skill
  emits, so it also demonstrates the expected build area.

When the user's request resembles part of this example (a domain, a component, or
the whole platform), prefer reading the matching file there for a filled-in,
compiling reference over reasoning from the template alone.

The example follows `references/coding-conventions.md`: its transactions
implement `do_*` with no field registry, its scoreboards compare through the
transaction, its sequencer is a typedef inside the agent (the class set is
parameterized, so it cannot sit at package scope), its env handles are `iagt` /
`oagt`, and `DATA_WIDTH` / `PIXEL_PER_CLOCK` are declared once as `video_tb_pkg`
parameters that the testbench imports. Its two domains (`FrameData`,
`FrameRowCtrl`) share one `video_if` because the DUT has **one clock** - they
are verification domains, not clock domains. Should the two ever disagree, the
references win.

## Where the templates are

```
third_party/uvm-snippet/ai-skill/templates/
├── FORMAT.md        # the template format - read this first, once
├── manifest.json    # index of every template (id, triggers, category, placeholders)
└── {systemverilog,tcl,python}/*.md
```

Always start from `manifest.json` to locate templates by `id`, `triggers`, or
`category` - do not read every file. Then read the specific `.md` you need.

If `third_party/uvm-snippet/ai-skill/templates/` is missing, the submodule is not
checked out: run `git submodule update --init --recursive`. If only the `*.md`
files are missing but the `*.snippets` sources exist (under
`third_party/uvm-snippet/ultisnips/`), regenerate them with
`python third_party/uvm-snippet/ai-skill/script/convert_ultisnips.py`.

## Filling a template

Each template is YAML frontmatter + one fenced code block whose body uses
`{{PLACEHOLDER}}` markers. The frontmatter `placeholders` list gives each marker
a default, a choice set, or a derivation rule. To instantiate:

1. Substitute every `{{NAME}}`: use the caller's value, else the `default`, else
   (for a choice) the first entry. The same `{{NAME}}` may appear many times -
   keep it consistent.
2. Resolve the two derived markers: `{{PARAM_SUFFIX}}` is `_param` when the
   referenced parameter placeholder is non-empty (parameterized class), otherwise
   empty; `{{PKG_NAME}}` defaults to the package file's base name.
3. A placeholder given an empty value simply collapses to nothing - except the
   sites listed under "Sites you must fill", which are never left as they stand.

`FORMAT.md` is the authoritative spec - read it once if anything is unclear.

### Sites you must fill

Some templates are deliberately wrong or blank at a point only the DUT can
settle, so that a person expanding the snippet has to stop there. The unfilled
text still compiles, so nothing will remind you. Settle each site from the DUT,
in both modes, and ask the user when the RTL or the spec does not answer it:

| Template | Site | As shipped | Fill in |
| :--- | :--- | :--- | :--- |
| `driver` | `pre_main_phase`, `while(vif.rst_n !== 0)` (plain text, no placeholder) | condition inverted: falls through while reset is still asserted | wait until reset is released, e.g. `while (vif.rst_n !== 1'b1)` for an active-low reset |
| `monitor` | `{{TAB_18}}` in `@({{TAB_18}} vif.clk)` | empty: triggers on both clock edges | the edge that ends the sample, normally the one chosen for `{{TAB_17}}` |
| `monitor` | `{{TAB_16}}`, default `vif.valid !== 1'b1` | placeholder signal name | the not-yet-valid condition on the interface's real qualifier |

Before handing off, check every generated driver and monitor against this table
and state the values you chose. A site left as shipped is a defect, even when
the smoke stage passes.

## Mode: single component

1. Find the template in `manifest.json` (match the user's intent to `triggers`/
   `description`).
2. Read it; ask the user for the values that matter (class name, transaction
   type, whether parameterized, any choices) and take defaults for the rest.
   Apply `references/coding-conventions.md`: no `protected`/`local`, `===`/`!==`
   for 4-state values, `do_*` methods instead of a `` `uvm_field_* `` registry
   in a transaction, `exp.compare(obs)` in a scoreboard, and a sequencer as a
   typedef unless it must carry handles.
3. Write the filled code to the file/path the user wants. Report the placeholders
   you set and any the user may still want to customize.

## Mode: full platform

Read `references/platform-layout.md` and `references/coding-conventions.md`
first - the former defines the file set, include order, clock-domain
partitioning, naming convention, the interface the classes assume, and how
components wire together; the latter defines how the code inside them must be
written. When a verified block is reused, by this platform or by a higher-level
one, read `references/platform-reuse.md` as well. Then:

1. **Gather inputs**: whether this platform reuses a verified sub-block's agent
   or whole env (if so, `import` its package — never `` `include `` its files;
   see `platform-reuse.md` → "Package split" — and reach the sub-block's
   internal signals with `bind`, through an interface whose signals are all
   `input` ports — see `platform-reuse.md` → "Observing a sub-block with
   `bind`"); whether a
   higher-level platform will reuse this block (only then is its package split
   in three); DUT module name and
   port list; **the clock domains, and which ports belong to each**; clock and
   reset names per domain; whether the class set is parameterized; which
   optional pieces are wanted (coverage, reference model + scoreboard, fault
   injector); single vs integrated env; the class prefix (PascalCase, e.g.
   `CtrlMgr`) and DUT name (snake_case, e.g. `ctrl_mgr`). Ask concisely; fall
   back to sensible defaults. The clock domain is the primary partitioning
   boundary - one interface, one driver and one monitor per domain, each
   domain's component set in `<TB_DIR>/class/<Domain>/` with the domain in the
   class prefix. Every file's base name equals what it defines (classes
   PascalCase `<Prefix><Token>`; package/interface/testbench snake_case
   `<dut>_tb_pkg` / `<dut>_<domain>_if` / `<dut>_tb`).
2. **Confirm the two output roots** - `<TB_DIR>` for sources, `<SIM_DIR>` for the
   build area - and follow the file placement in `platform-layout.md` → "Output
   layout".
3. **Build one interface per clock domain** - `<dut>_<domain>_if` (or plain
   `<dut>_if` when there is only one) from the `interface` template, replacing
   its example I/O with that domain's DUT ports. Each supplies the
   `drv_mp`/`mon_mp`/`dut_mp` modports, the `cb` clocking block, `clk`/`rst_n`,
   and the `clk_cnt` timestamp counter that the driver/monitor/config/testbench
   rely on (see `platform-layout.md`). `Config` then carries one virtual handle
   per domain, and `uvm_config_db` keys carry the domain name. Add
   `<dut>_tb_defines.svh` only for a value that must be visible in both module
   and class scope - everything else is a package `parameter`/`typedef`.
4. **Fill the class templates** in include order, keeping type and instance names
   consistent across components (the env must reference the exact class names you
   declared). Resolve `{{PARAM_SUFFIX}}` from the parameterization choice. For a
   directed platform, build both agents from the one `agent` template - active
   `iagt`, and monitor-only `oagt` (delete its `sqr`/`drv` declarations,
   `create()`s, the `is_active = cfg.drv_en;` line, and the active-only
   `connect_phase` block; do not set `is_active`). Enable optional features by
   setting the `Config` member defaults (e.g. `scb_en = 1`) - the test/testbench
   do not. When the scoreboard is enabled, also emit a scoreboard-check test
   (`<Prefix>ScbTest`) from `test__uvm-test-to-verify-scoreboard`, extending the
   base test. Always emit a smoke test (`<Prefix>SmokeTest`) from
   `test__uvm-smoke-test` too. While filling them, apply
   `references/coding-conventions.md`:
   - the **transaction** gets `do_copy`/`do_compare`/`convert2string`/`do_print`
     from the `transaction__reload-*` templates, and its `` `uvm_field_* ``
     registry is deleted - never both;
   - the **scoreboard** checks values with `exp.compare(obs)`, never field by
     field;
   - the **sequencer** is `sequencer__uvm-sequencer-type-specialization` (a
     typedef in the package, no file), and only a sequencer carrying handles
     uses `sequencer__uvm-sequencer-extended-class`;
   - class members stay public - no `protected`/`local`;
   - 4-state values are compared with `===`/`!==`, including in the bodies you
     write by hand.
   Group tests and sequences into `class/Test/<Function>/` and
   `class/Seq/<Function>/` once there are three or more of them; keep `class/`
   flat below that.
5. **Emit** the `package` (`<dut>_tb_pkg`) - regenerate its `` `include `` list
   to name your actual `<Prefix>*.sv` files (one class per file, in include
   order, each with its sub-directory path relative to the package file), and
   keep the `<Prefix>Sqr` typedef the template declares after the transaction
   include. **Only when a higher-level platform reuses this block**, emit three
   packages instead: `<dut>_agent_pkg` (Config/Txn/Drv/Mon/Agt + base
   sequences, and the `<Prefix>Sqr` typedef), `<dut>_env_pkg`
   (RefMdl/Scb/ScbFI/Cov/Env + virtual sequences, importing the agent package)
   and `<dut>_test_pkg` (Test/ScbTest, importing *both* of the others). No
   package re-exports another: a wildcard `export` only passes on the names the
   middle package happens to use itself, so every consumer imports directly what
   it uses. Then emit the `testbench` (`<dut>_tb`), wiring the DUT's ports to
   each domain's `tb_if.*` (the template leaves `u_dut()` empty). The testbench
   imports `<dut>_tb_pkg` - or, for a split block, the agent package for the
   types it names **and** the test package, which it names nothing from:
   without that import the test classes are not elaborated and `run_test` fails
   with `INVTST` at time 0.
6. **Emit the build flow** into `<SIM_DIR>/`: `sim.py` from the `sim` template
   (do **not** emit the `tcl` do-scripts) and `src_filelist.txt` (RTL) +
   `tb_file_list.txt` (defines, when present → every interface → package →
   testbench). List paths relative to `<SIM_DIR>/`; set `TB_MODULE`,
   `DEFAULT_TEST` to your base test class (`<Prefix>Test`) and
   `DEFAULT_QUESTA_HOME` to the target QuestaSim install. Write `regress.txt`
   tagging the smoke test `smoke`, the base test `check,cov` and the
   scoreboard-check test `check` with `allow-uvm-errors=<Prefix>Scb` (format in
   `platform-layout.md` → "Simulation flow").
7. **Summarize** what was generated and the customization points left as TODOs
   (DUT-specific interface signals, transaction fields and their `do_*` bodies,
   driver `drive_req`, monitor sampling, coverage bins, reference-model
   behavior, and any cross-domain latency reference).

### Pitfalls (details in `platform-layout.md` → "Gotchas")

- The single `env` declares `cov`/`mdl`/`scb`/`fi` handles unconditionally, so
  those class files must **exist to compile** even when disabled by config flags -
  generate disabled ones as stubs. "Scaling down" means config flags + stubs, not
  omitting files; to truly drop a component, hand-edit the env.
- A directed platform builds **two** agents/transactions/monitors from the single
  `agent`/`transaction`/`monitor` templates (active `iagt`; monitor-only `oagt`
  with `sqr`/`drv` removed, no `is_active`). With several clock domains, that
  pair is per domain.
- The stock `transaction` template ships a `` `uvm_field_* `` registry; it must
  be **replaced** by the `do_*` methods, not supplemented (they
  double-implement copy/compare/print).
- `clk_cnt` is per clock domain, so a latency check across domains needs a
  stated reference domain - or drop `latency_check` and keep the value check.
- Monitor payload sampling and the DUT port wiring are manual; `ref_latency`
  drives both the latency check and the expected-FIFO depth (default `0`).
- The driver's `drive_req` and the monitor's `sample_txn` bodies are reference
  stubs - prepend a "reference only, review manually" comment to each.
- Keep the non-empty checks in every monitor and scoreboard, and the scoreboard's
  leftover check (`coding-conventions.md` → "Empty runs fail", "Leftover
  transactions fail"): without them an idle platform, or a DUT that drops its
  last outputs, passes with 0 errors.
- The driver's reset wait and the monitor's sample edge ship unusable on purpose;
  see "Sites you must fill".
- A UVM timeout is a count of simulator steps (picoseconds under `-t 1ps`);
  give `--uvm-timeout` a unit, e.g. `500us`, never a bare number.

## Verification

Run the generated platform through the stages in
`references/simulation-flow.md`, each gated on the one before. Each stage has
its own rule for who may start it (`simulation-flow.md` → "Who may start each
stage"):

1. `python sim.py regress --stage smoke` — **run it yourself.** The platform
   builds, and traffic reaches every monitor.
2. `python sim.py regress --stage check --seeds <n>` — **only after smoke
   passes and the user has given permission**; ask, naming `<n>`. The DUT
   matches the reference model over random seeds, and the scoreboard-check
   test shows the checkers can fail.
3. `python sim.py regress --stage cov --seeds <n>` — **only when the user
   asks for coverage**; never start it, or offer it, on your own. Coverage
   from the passing runs, merged into an HTML report.

Before handing off, smoke must pass; fix any compile errors or failures in the
generated files first. Then ask for permission to run check. If it is granted,
fix what it finds, and report failing seeds with the replay command from
`simulation-flow.md`; if it is not, hand off with check marked as not yet run.
If no simulator is available, at least re-read the generated package/testbench
to confirm names, include order, and interface modport usage are internally
consistent.
