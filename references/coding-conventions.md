# UVM code conventions

Rules every file this skill writes must follow — the templates already comply
where they can, but the driver body, the monitor sampling, the reference model,
the coverage bins and every hand-written line around a template do not come
from the library, so the rules are stated here rather than assumed.

`platform-layout.md` covers *structure* (file set, output layout, clock-domain
partitioning, wiring). This file covers *code*. When a template's stock text
contradicts a rule below, the rule wins and the filled template is adapted.

## Naming

- **Direction prefix `i` / `o` is relative to the DUT port direction**, never to
  the component's own port direction: `iagt` / `imon` sit on the DUT inputs,
  `oagt` / `omon` on the DUT outputs. The same reading applies to the TLM port
  names `imon_getp` / `omon_getp` — an input-side monitor feeds them.
- **No underscore after the prefix**: the env handles are `iagt` and `oagt`,
  spelled like `imon` / `omon`. (`i_agt` / `o_agt` was the old spelling; the
  templates no longer use it.)
- **No domain prefix on these handles**, even for a multi-clock-domain platform.
  Each handle lives inside one env subtree, so there is nothing to disambiguate;
  the domain appears in the *component class names and directories* instead
  (see `platform-layout.md` → "Clock-domain partitioning").

## Member access: public by default

Declare class members public. Do **not** add `protected` or `local`.

This is a default, not a ban: members inherited from a UVM base class keep
whatever access that class gave them. It is also a prerequisite for the
transaction rule below — `do_copy` and `do_compare` reach into the peer object's
fields after `$cast`, which public members make straightforward.

## 4-state comparison

- Compare 4-state values (`logic`, `reg`, `wire`, and any packed type built from
  them) with `===` / `!==`. With `==`, an X or Z on either side yields X, which
  an `if` then treats as false — a mismatch silently reads as "equal enough".
- Keep `==` / `!=` for 2-state types (`int`, `bit`, `byte`, `shortint`), for
  enums (`uvm_active_passive_enum`, verbosity levels) and for counts. Using
  `===` there is noise.
- Detect unknowns with `$isunknown(expr)`, not by comparing against `'x`.

This applies with full force to the hand-written bodies: the driver's
`drive_req`, the monitor's `sample_txn` valid qualifier and payload capture, the
reference model's `ref_proc`, and any assertion added to the interface.

## Transactions: `do_*` methods, not field automation

The transaction class implements, at minimum, `do_copy`, `do_compare`,
`convert2string` and `do_print`, and **does not** register its fields with the
`` `uvm_field_* `` macros. Fill them from the `transaction__reload-do-copy-function`,
`transaction__reload-do-compare-function`,
`transaction__reload-convert2string-function` and
`transaction__reload-do-print-function` templates.

- `do_compare` returns `bit`, and that bit is the aggregate of the comparer's
  own miscompare count — in UVM 1.2, `return (comparer.result == 0);` (the class
  exposes `result` as a variable; there is no `get_result()`). It must not
  return `1` unconditionally.
- Hand every mismatch to the comparer (`comparer.compare_field_int(...)`) so its
  count and `show_max` stay meaningful. For a large array, compare the size and
  then pass only the differing elements — looping the whole array through the
  comparer is correct but unusably slow.
- The `transaction__reload-do-compare-function` template compares with `===`
  instead, which is shorter to type by hand. Its verdict is correct, since
  `compare()` also checks the value `do_compare` returns, but it does not say
  which field differed. Generated code uses the comparer; do not report the
  `===` form in a hand-written transaction as a defect.
- `convert2string` is the single source of the object's text form; `do_print`
  reuses it instead of repeating the field list.
- Field automation and `do_*` are mutually exclusive. The
  `` `uvm_field_* `` registries (`transaction__uvm-transaction`'s stock body and
  the `basic__*-field-automation-registry` snippets) remain in the library and
  stay available for a one-off object, but a generated transaction uses the
  `do_*` form; adding both double-implements copy/compare/print.

## Scoreboard: compare through the transaction

The scoreboard checks values by calling the transaction's comparison method —
`exp_txn.compare(obs_txn)` — and never by comparing fields one at a time. The
comparison method *is* `do_compare` from the rule above, so the two are one
mechanism: a field-by-field check hand-added to a generated scoreboard bypasses
`do_compare` and is a defect, not an optimization.

Report on the aggregate result, and print the stimulus, expected and observed
transactions (via `convert2string` / `print`) when it fails or when the
verbosity is `UVM_DEBUG`.

## Empty runs fail

A run in which nothing happened reports no errors, so "0 errors" alone proves
nothing. Every component that observes or checks traffic must turn an empty run
into a failure:

- **Monitors** count the transactions they write to `ap` and, in `check_phase`,
  raise `` `uvm_error `` with `no transaction observed during the test.` when the
  count is zero.
- **Scoreboards** count the comparisons `value_check` makes and, in
  `check_phase`, raise `` `uvm_error `` with `no transaction compared during the
  test.` when the count is zero — traffic seen by the monitors but never
  compared means the checking path is broken.

The `monitor` and `scoreboard` templates carry both checks; keep them in every
hand-written component of either kind, and never remove one to make a test pass.
The smoke stage relies on the monitors' check alone, since its scoreboards are
off (see `simulation-flow.md`).

## Leftover transactions fail

A scoreboard driven by the observed output never notices an output that does not
come. In `check_phase`, after the non-empty check, it drains `imon_getp` and
`mdl_getp` and raises one `` `uvm_error `` with both counts if anything is left.

- **Both ports are drained.** `scb_exp_fifo` is bounded by `ref_latency`, so the
  model may still hold expected transactions back; the stimulus FIFO is
  unbounded and gives the exact number of missing outputs.
- **The drain time must exceed the DUT latency.** The base test waits 1000 ns
  after the last sequence; a transaction still inside the DUT when it ends is
  reported as missing. Raise `set_drain_time` for a slower DUT, and never lower
  the error to a warning.
- **A free-running reference model is the exception.** One that produces expected
  data without consuming stimulus always has some waiting, so its scoreboard
  leaves the check out and says so in a comment.

The `scoreboard` template carries the check.

## Sequencer: type specialization by default

A sequencer that only carries a transaction type is a typedef, not a class:

```systemverilog
typedef uvm_sequencer #(.REQ (<Prefix>Txn)) <Prefix>Sqr;
```

Take it from `sequencer__uvm-sequencer-type-specialization` and declare it in the
package — the agent package, for a split block (see `platform-reuse.md`) — so no
`<Prefix>Sqr.sv` file exists.

**A parameterized class set cannot put it at package scope** — a typedef takes no
parameters of its own. Declare it instead inside the parameterized class that
needs it, next to the transaction typedef it depends on:

```systemverilog
typedef <Prefix>Txn #(DATA_WIDTH) TXN;
typedef uvm_sequencer #(.REQ (TXN)) SQR;
```

The agent then declares `SQR sqr;` and builds it with `SQR::type_id::create`.

A sequence that only needed `p_sequencer` as a `uvm_config_db` context does not
need the handle typed at all: use `m_sequencer` and drop
`` `uvm_declare_p_sequencer ``.

Use `sequencer__uvm-sequencer-extended-class` — a real class in its own file —
only when the sequencer must carry something: a virtual sequencer holding
sub-sequencer handles, or a member a sequence genuinely reaches through
`p_sequencer`. `sequencer__uvm-virtual-sequencer` is always the extended form.

## Parameters shared by the testbench and the tests

The testbench is module scope and the tests are class scope, so a value both
need has to come from one place:

- **Default to the package.** Declare it as a `parameter` or `typedef` in
  `<dut>_tb_pkg` (in the agent package, for a split block); the testbench gets it
  by importing that package, the classes by being inside or importing it. In a
  block that is reused, prefix the name with the block (`platform-reuse.md` →
  "Constraints that reuse adds").
- **A macro only when the package cannot serve.** That is the narrow case of a
  value needed *before* or *outside* the package — a port width in the
  testbench's own wire declarations, or an interface parameter. Put those, and
  only those, in `<dut>_tb_defines.svh`: an `` `ifndef ``-guarded file at
  `<TB_DIR>/` root, listed **first** in `tb_file_list.txt`. There is no template
  for it; write the guard, one `` `define `` per value, and `` `endif `` naming
  the guard.
- **Do not duplicate a literal** between the testbench and a class. If the same
  number appears in both, one of the two forms above is missing.
