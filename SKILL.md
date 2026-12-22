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

This skill generates UVM SystemVerilog code from the template library in the `third_party/uvm-snippet` submodule, in two
modes: a **full platform** for a DUT, or a **single component** on demand.

This file is the procedure. Each rule is written out in one reference only, so read the ones a step names before doing
that step:

| Reference | Holds | Read it |
| :--- | :--- | :--- |
| `references/coding-conventions.md` | how the code must be written | always, before emitting any SystemVerilog |
| `references/platform-layout.md` | file set, naming, clock domains, wiring, gotchas | for a full platform |
| `references/simulation-flow.md` | running `sim.py`, judging a run, the three stages | before running anything |
| `references/platform-reuse.md` | package split, file lists per package, `bind` | only when a verified block is reused, by this platform or by a higher-level one |

Where a template's stock text contradicts a reference, the reference wins: adapt the filled template.

## Templates

```text
third_party/uvm-snippet/ai-skill/templates/
├── FORMAT.md        # the template format; read once if anything is unclear
├── manifest.json    # index of every template (id, triggers, category, placeholders)
└── {systemverilog,tcl,python}/*.md
```

Locate templates in `manifest.json` by `id`, `triggers` or `category`, then read only the `.md` files you need. If the
directory is missing, run `git submodule update --init --recursive`. If only the `*.md` files are missing, regenerate
them with `python third_party/uvm-snippet/ai-skill/script/convert_ultisnips.py`.

A template is YAML frontmatter plus one code block with `{{PLACEHOLDER}}` markers. To fill it:

1. Substitute every `{{NAME}}` consistently: the caller's value, else the `default`, else the first of its `choices`.
2. Resolve the derived markers: `{{PARAM_SUFFIX}}` is `_param` when the class is parameterized, otherwise empty;
   `{{PKG_NAME}}` is the package file's base name.
3. An empty value collapses to nothing, except at the sites below.

### Sites you must fill

Some templates are deliberately wrong or blank at a point only the DUT can settle, so that a person expanding the
snippet has to stop there. The unfilled text still compiles, so nothing will remind you. Settle each site from the DUT,
in both modes, and ask the user when the RTL or the spec does not answer it:

| Template | Site | As shipped | Fill in |
| :--- | :--- | :--- | :--- |
| `driver` | `pre_main_phase`, `while(vif.rst_n !== 0)` (plain text, no placeholder) | condition inverted: falls through while reset is still asserted | wait until reset is released, e.g. `while (vif.rst_n !== 1'b1)` for an active-low reset |
| `monitor` | `{{TAB_18}}` in `@({{TAB_18}} vif.clk)` | empty: triggers on both clock edges | the edge that ends the sample, normally the one chosen for `{{TAB_17}}` |
| `monitor` | `{{TAB_16}}`, default `vif.valid !== 1'b1` | placeholder signal name | the not-yet-valid condition on the interface's real qualifier |

Before handing off, check every generated driver and monitor against this table and state the values you chose. A site
left as shipped is a defect, even when the smoke stage passes.

## Worked example

`third_party/digital-verify/example/video` is a complete platform built from these templates. Prefer its matching file
over reasoning from a template alone; its `README.md` explains the architecture. Its DUT has one clock, so its two
verification domains (`FrameData`, `FrameRowCtrl`) share one `video_if`; a DUT with several clocks gets one interface
per clock instead. Its class set is parameterized, so its sequencer typedef sits inside the agent. If the example and
the references disagree, the references win.

## Mode: single component

1. Find the template by matching the request to `triggers` / `description` in `manifest.json`, and read it.
2. Ask for the values that matter (class name, transaction type, parameterized or not, any choices); take defaults for
   the rest.
3. Write the file where the user wants it, following `coding-conventions.md`. Report the placeholders you set and those
   the user may still want to change.

## Mode: full platform

Read `platform-layout.md` and `coding-conventions.md` first; section names below are in `platform-layout.md` unless
another file is named.

1. **Gather inputs.**\
   Ask concisely, with sensible defaults, for:
    - the DUT module name, port list and parameters, and whether the class set is parameterized;
    - the clock domains, the ports of each, and the clock and reset names;
    - the optional pieces wanted: coverage, reference model and scoreboard, fault injector;
    - single or integrated env;
    - whether this platform reuses a verified block, or a higher-level one will reuse it; if so, read
      `platform-reuse.md` now;
    - the class prefix (`CtrlMgr`), the DUT name (`ctrl_mgr`), and the two output roots `<TB_DIR>` and `<SIM_DIR>`.
2. **Build one interface per clock domain** ("Interface", "Clock-domain partitioning").
3. **Fill the class templates** in include order ("File set and components"), using the exact class names you declared
   in every cross-reference. Make the input and output agents from the one `agent` template ("Input and output path"),
   stub the disabled components ("Gotchas"), and enable features through the `Config` defaults ("Wiring contract").
4. **Emit the tests**: base, smoke, and the scoreboard check when the scoreboard is enabled ("Tests").
5. **Emit the package and the testbench** ("Package and testbench").
6. **Emit the build flow** into `<SIM_DIR>` ("Simulation flow files").
7. **Verify** as described below.
8. **Summarize** what was generated, the values chosen at the sites you must fill, and what is left to the user: the
   transaction fields and their `do_*` bodies, `drive_req`, the monitor sampling, the coverage bins, the reference
   model, and any cross-domain latency reference.

## Verification

Run the stages in order, each gated on the one before (`simulation-flow.md` → "Simulation stages"):

1. `python sim.py regress --stage smoke` — **run it yourself**, and fix the generated files until it passes.
2. `python sim.py regress --stage check --seeds <n>` — **only after smoke passes and the user has given permission**.\
   Ask, naming `<n>`. Fix what it finds in the generated files, and report failing seeds with their replay command.
   Without permission, hand off with check marked as not yet run.
3. `python sim.py regress --stage cov --seeds <n>` — **only when the user asks for coverage**.\
   Never start it or offer it on your own.

If no simulator is available, re-read the generated package and testbench for consistent names, include order and
modport usage, and say that nothing was simulated.
