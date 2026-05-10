# Backend And Regression Testing

## Backend Script

The Verilog/SystemVerilog backend is:

```text
fizzim.pl
```

It supports Fizzim 2.0 features including forks, state groups, state-group
default entries, transition actions, and widened debug `statename` output.

When invoking the backend directly, prefer shell redirection:

```sh
perl fizzim.pl < input.fzm > output.sv
```

This matches the original Fizzim documentation and avoids ambiguity between
backend options and positional input filenames.

After state-group and fork expansion, lower-priority transitions that are
unreachable behind an unconditional transition are pruned before code
generation. This keeps expanded diagrams compatible with legacy priority checks.

## Public Backend Testcase

The public testcase area uses one feature-rich source diagram:

```text
testcases/generic_state_machine.fzm
```

The flow compares:

- feature RTL generated directly from the Fizzim 2.0 diagram,
- golden RTL generated from a Fizzim 1.0-compatible diagram using the pinned
  legacy backend at `testcases/tb/legacy/fizzim_5_20.pl`.

The generated compatibility diagram is:

```text
testcases/generated/generic_state_machine_fizzim1.fzm
```

It is generated, not hand-maintained.

## What The Compatibility Generator Does

`testcases/generate_fizzim1_compat.js` expands Fizzim 2.0 modeling conveniences
into old-style Fizzim constructs:

- state-group outputs are copied to child states when blank,
- state-group exits are copied to every child state,
- transitions into a group are redirected to the selected default entry state,
- forks are expanded into direct transitions with combined equations,
- transition actions are converted into equivalent source-state `regdp`
  assignments,
- unreachable lower-priority expanded transitions behind unconditional
  transitions are pruned.

The compatible diagram removes `<fork>`, `<stategroup>`, and `<entryState>`.

## Running Tests

From the repo root:

```sh
make test
```

or:

```sh
bash testcases/run_backend_flow.sh
```

The script uses:

- `perl` on `PATH`, or `PERL_BIN`, or `FIZZIM_PERL`,
- `node` to generate the Fizzim 1.0-compatible diagram,
- `xrun` when available,
- otherwise `iverilog`/`vvp`,
- `yosys` when available for syntax/synthesis checks.

Override the old backend with:

```sh
FIZZIM1_BACKEND=/path/to/old/fizzim.pl make test
```

Generated diagrams, RTL, simulator outputs, and Yosys scripts live under:

```text
testcases/generated/
```
