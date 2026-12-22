# Reusing a verified block

Read this only when a platform reuses a block that was verified on its own, or when a higher-level platform will reuse
the block being built. Everything else — file set, naming, output layout, wiring — is in `platform-layout.md`, and holds
unchanged here.

## Package split

A block verified on its own keeps **one package**, `<dut>_tb_pkg`. A block that a higher-level platform reuses splits
its class set across **three packages**, so the upper platform takes either the whole `Env` or only the agent by
importing the layer it needs.

### When to split

- **Nothing above reuses the block**\
  Keep the single `<dut>_tb_pkg`. This is the default, including for the top module of a design.
- **A higher-level platform reuses it, or is planned to**\
  Split that block into the three packages below. The upper platform follows the same rule: unless something reuses
  *it*, it keeps a single `<top>_tb_pkg` that imports the reused block's packages.

Splitting later is mechanical: divide the `` `include `` lines between three package files, add the `import` lines,
split the file list. The class files do not change, so a block can start with one package and be split the day
something reuses it.

**Reuse means importing the package, never `` `include ``-ing the files again.** Including them compiles the same
classes into a second package: `sub_a_agent_pkg::SubATxn` and `top_tb_pkg::SubATxn` are then two incompatible types,
their TLM ports cannot connect, and the factory holds two registrations under one name.

### What goes where

| Package | Holds | Imported by |
| :--- | :--- | :--- |
| `<dut>_agent_pkg` | `Config`, `Txn`, the `Sqr` typedef, `Drv`, `Mon`, `Agt`, the base sequences | an upper platform that borrows only the agent; this block's env package |
| `<dut>_env_pkg` | `RefMdl`, `Scb`, `ScbFI`, `Cov`, `Env`, the virtual sequences (and virtual sequencer) | an upper platform that instantiates the whole `Env` |
| `<dut>_test_pkg` | every test | only this block's own testbench |

- `Config` lives in the agent package because the driver and monitor need it.
- Base sequences only need `Txn`, so they follow the agent; virtual sequences address the env's sequencer handles, so
  they follow the env.
- Tests get a package of their own so an upper platform never pulls them in: a block's test assumes it *is*
  `uvm_test_top`.
- All three come from the `package` template with a regenerated `` `include `` block; only the agent package carries
  the `<Prefix>Sqr` typedef.
- **The split changes no file placement**\
  The three package files sit side by side in `<TB_DIR>/class/`, and every class file stays where `platform-layout.md` →
  "Output layout" puts it.

### Every consumer imports directly what it uses

No package re-exports another. Each package, and the top module, imports every package whose names it uses:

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

- **Do not build a facade with `export sub_a_agent_pkg::*`**\
  A wildcard import is resolved on demand, so a wildcard `export` passes on only the names the middle package's own code
  happens to use; what an importer sees then depends on that package's implementation. If a facade is ever wanted,
  export names one by one (`export sub_a_agent_pkg::SubATxn;`).
- **The top module imports the test package even though it names nothing from it**\
  `run_test` resolves the test by string, so the package must be elaborated for the factory to hold its registrations.
  Without the import the platform compiles and then fails at time 0 with `UVM_FATAL [INVTST]`.
- The upper platform composes reused envs with `environment__uvm-integrated-environment`: it nests `env0` / `env1` and
  points a virtual sequencer's `sqrN` at `envN.iagt.sqr`.

### Constraints that reuse adds

- **The class prefix must be unique across the whole project**\
  Classes from several blocks share one simulation; a repeated `<Prefix>` collides in the factory.
- **Package-scope parameters carry the block prefix**\
  For example `SUB_A_DATA_WIDTH`. If two wildcard-imported packages both declare `DATA_WIDTH`, referring to that name is
  a compile error.
- **`uvm_config_db` keys carry the block name as well as the clock domain**\
  Two blocks each setting a plain `"cfg"` overwrite each other.
- **A reused block's class names are frozen**\
  File base name equals class name, so renaming one breaks every platform that imports it.

## File lists per package

A reusable block gets one file list per package, so an upper platform picks the layer it needs by nesting `-f`
(QuestaSim reads a `-f` inside a file list):

```text
# top's tb_file_list.txt
-f ../../sub_a/tb/sub_a_env_file_list.txt     # whole env (pulls in its agent list)
-f ../../sub_b/tb/sub_b_agent_file_list.txt   # agent only
../tb/top_if.sv
../tb/class/top_tb_pkg.sv
../tb/top_tb.sv
```

- A block's interface belongs to its agent list, since the agent needs the `virtual <dut>_if` type.
- Its `<dut>_tb.sv` and test package appear **only** in its own `<SIM_DIR>`.
- A file appears in exactly one list, or it is compiled twice.
- Packages compile agent -> env -> test, and a reused block's packages precede the ones that import them.

## Observing a sub-block with `bind`

When the DUT contains a block that was verified on its own, that block's ports are internal wires of the DUT: upstream
RTL drives them, not the testbench. The upper testbench reaches them with `bind`, which places an interface *inside* the
sub-block instance, wired to signals of that scope.

**An interface used with `bind` must declare every signal as an `input` port.** Those ports are the only way the bind
can connect it to the sub-block's signals, and an interface whose signals all arrive as inputs drives nothing, so it
cannot fight the RTL that already drives those wires.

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

No clocking block, no internal variable and no declaration initializer: nothing inside is ever driven. Only a `mon_mp`
modport is needed.

The stock `interface` template is the *active* kind — its DUT signals are internal variables driven through the `cb`
clocking block — so do not bind it: a bind cannot reach those variables, and the clocking-block outputs would be a
second driver on the same wires.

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

- **The port connections name signals of the target scope**\
  That is `u_sub` here, not the testbench, and they may be internal signals as well as ports. Taking `clk` and `rst_n`
  from that scope puts the interface, and its monitor, in the sub-block's clock domain. Pass parameter values visible
  from that scope, typically the sub-block's own parameters.
- **Target an instance path or a module name**\
  `u_dut.u_sub` observes one instance; a module name places one interface in every instance of that module, and the
  testbench then fetches each by its own path.
- The statement lives in the upper testbench file, never in the sub-block's sources.

### Handing the handle over, and running passive

The testbench sets the config's handle by hierarchical path, as for an interface it instantiated itself; no
`uvm_config_db` registration from inside the DUT is needed:

```systemverilog
sub_cfg.vif    = u_dut.u_sub.tb_sub_if;
sub_cfg.drv_en = UVM_PASSIVE;
```

Set `drv_en = UVM_PASSIVE` before distributing the config. The sub-block's input agent then builds only its monitor,
while its scoreboard keeps comparing `iagt` against `oagt` — the sub-block is checked in place, inside the larger
design.
