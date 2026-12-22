# UVM code conventions

Rules for every line of SystemVerilog this skill writes, hand-written bodies included: `drive_req`, `sample_txn`,
`ref_proc`, the coverage bins and any assertion do not come from the library. Where a template's stock text contradicts
a rule, the rule wins and the filled template is adapted. File set, naming of files and wiring are in
`platform-layout.md`.

## Handle names

- The prefix `i` / `o` follows the DUT port direction, never the component's own: `iagt` / `imon` sit on the DUT
  inputs, `oagt` / `omon` on its outputs. The TLM ports `imon_getp` / `omon_getp` read the same way.
- There is no underscore after the prefix: `iagt`, not `i_agt`.
- These handles take no clock-domain prefix. The domain is in the class names and directories.

## Member access

Declare class members public; do not add `protected` or `local`. Members inherited from a UVM base class keep the access
that class gave them. `do_copy` and `do_compare` rely on this to reach the peer object's fields.

## 4-state comparison

- Compare 4-state values (`logic`, `reg`, `wire` and packed types built from them) with `===` / `!==`. With `==`, an X
  or Z yields X, which an `if` treats as false, so a mismatch goes unnoticed.
- Keep `==` / `!=` for 2-state types (`int`, `bit`, `byte`, `shortint`), enums and counts.
- Detect unknowns with `$isunknown(expr)`, not by comparing against `'x`.

## Transactions: `do_*` methods, not field automation

A transaction implements at least `do_copy`, `do_compare`, `convert2string` and `do_print`, from the four
`transaction__reload-*` templates. Delete the `` `uvm_field_* `` registry of the stock `transaction__uvm-transaction`
body: keeping both implements copy, compare and print twice. The registry snippets remain available for a one-off
object.

- `do_compare` returns the aggregate of the comparer's miscompare count, in UVM 1.2 `return (comparer.result == 0);`
  (`result` is a variable; there is no `get_result()`). It never returns `1` unconditionally.
- Hand every mismatch to the comparer (`comparer.compare_field_int(...)`), so that the report names the field. For a
  large array, compare the size, then pass only the differing elements; passing all of them is unusably slow.
- The `do_compare` template compares with `===` instead, which is shorter to type by hand. Its verdict is correct, but
  it does not say which field differed. Generated code uses the comparer; do not report the `===` form in a hand-written
  transaction as a defect.
- `convert2string` is the single source of the text form, and `do_print` reuses it.

## Scoreboard: compare through the transaction

The scoreboard checks values with `exp_txn.compare(obs_txn)`, never field by field: a hand-added field check bypasses
`do_compare` and is a defect. On a mismatch, or at `UVM_DEBUG`, print the stimulus, expected and observed transactions.

## Empty and incomplete runs fail

A run in which nothing happened, or in which the DUT dropped its last outputs, reports no errors by itself. The
`monitor` and `scoreboard` templates turn both into a `` `uvm_error `` in `check_phase`. Keep these checks in
hand-written components too, and never remove one or lower it to a warning to make a test pass:

- **Monitor**: `no transaction observed during the test.` when it wrote nothing to `ap`.
- **Scoreboard, empty.**\
  `no transaction compared during the test.` when `value_check` never ran. `sim.py` recognizes these two texts, so keep
  the wording.
- **Scoreboard, leftover.**\
  `DUT output missing: …` when anything is left in `imon_getp` or `mdl_getp`. Drain both: the expected FIFO is bounded,
  so only the stimulus FIFO gives the exact number of missing outputs.

Two cases need care with the leftover check:

- The base test waits 1000 ns after the last sequence. A transaction still inside a slower DUT is reported as missing,
  so raise `set_drain_time` above the DUT latency.
- A free-running reference model, which produces expected data without consuming stimulus, always has some waiting. Its
  scoreboard leaves the check out and says so in a comment.

## Sequencer

A sequencer that only carries a transaction type is a typedef, not a class, and has no file
(`sequencer__uvm-sequencer-type-specialization`). Declare it in the package, or in the agent package of a split block:

```systemverilog
typedef uvm_sequencer #(.REQ (<Prefix>Txn)) <Prefix>Sqr;
```

A typedef takes no parameters of its own, so for a parameterized class set declare it inside the agent instead, and
build it with `SQR::type_id::create`:

```systemverilog
typedef <Prefix>Txn #(DATA_WIDTH) TXN;
typedef uvm_sequencer #(.REQ (TXN)) SQR;
```

Use a real class in its own file only when the sequencer must carry something: a virtual sequencer
(`sequencer__uvm-virtual-sequencer`), or a member that a sequence reaches through `p_sequencer`
(`sequencer__uvm-sequencer-extended-class`). A sequence that needs `p_sequencer` only as a `uvm_config_db` context uses
`m_sequencer` and drops `` `uvm_declare_p_sequencer ``.

## Parameters shared by the testbench and the tests

A value that both the testbench (module scope) and the classes need is declared once, never as two literals:

- **By default in the package**\
  A `parameter` or `typedef` in `<dut>_tb_pkg`, or in the agent package of a split block, where the name also carries
  the block prefix (`platform-reuse.md` → "Constraints that reuse adds"). The testbench imports it and uses it for its
  own declarations and to set the interface parameters: `<dut>_if #(.WIDTH (WIDTH)) tb_if (…)`. The interface file is
  compiled before the package and cannot import it, so it takes such values as parameters.
- **As a macro only for the preprocessor**\
  That is a value `` `ifdef `` or another directive needs. Put it in `<dut>_tb_defines.svh` at the `<TB_DIR>/` root,
  listed first in `tb_file_list.txt`. There is no template: write an `` `ifndef `` guard, one `` `define `` per value,
  and `` `endif `` naming the guard.
