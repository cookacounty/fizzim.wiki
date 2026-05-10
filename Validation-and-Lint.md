# Validation And Lint

Fizzim 2.0 adds `Tools > Validate / Lint Diagram`, which combines the original
structural checks with deeper RTL/FSM review.

## Implemented Checks

- Runs structural validation and includes those errors in the lint report.
- Checks source-local transition priorities:
  - priority must be an integer from `0` to `1000`,
  - duplicate priorities from the same source are errors,
  - an always-true/default transition above lower-priority transitions is an
    error because lower-priority transitions cannot be reached,
  - multiple prioritized transitions without a default branch are warnings.
- Checks fork structure:
  - no incoming transition is an error,
  - fewer than two outgoing transitions is an error,
  - multiple branches without a default branch is a warning.
- Checks transition equations for references that are not declared inputs,
  outputs, internals, or built-in FSM signals.
- Checks reachability from `reset_state` through normal transitions, state-group
  exits, group default entries, and forks.
- Checks states with no outgoing transition when implied loopback is off.
- Checks transition actions for blank RHS values and likely full assignments.
- Checks registered outputs for missing reset values.

## Lint Showcase Diagram

Open this diagram in the GUI:

```text
testcases/generic_state_machine_lint_issues.fzm
```

It intentionally includes common lint findings:

- undeclared transition-equation identifiers,
- out-of-range priorities,
- fork branch coverage issues,
- duplicate source-local priorities,
- missing registered-output reset values,
- an unreachable state,
- a transition into a fork with no outgoing branch,
- a fork branch with no incoming transition.

The lint showcase is not used by `make test`.

## RTL Rationale

Hardware FSMs are safest when intent is explicit:

- every reset path lands in a known reachable state,
- every state has defined next-state behavior,
- priority logic is intentional,
- default behavior is explicit,
- forked control flow resolves to concrete destination states,
- transition actions are expressions the backend can place into generated
  assignments safely.

Multiple incoming transitions to the same fork are valid. The backend crosses
each incoming transition with each outgoing branch and combines equations with
logical AND.

These checks align with common RTL lint themes from tools such as Verilator,
Verible, Yosys, and simulator compilers: incomplete decision coverage,
unreachable branches, accidental priority logic, bad assignment style, and
synthesis/simulation mismatch risk.

## Future Lint Ideas

- Detect exact duplicate conditions from the same source.
- Detect simple complementary branch coverage, such as `pass` plus `!pass`.
- Detect transition shadowing where an earlier condition contains a later one.
- Detect fork cycles and backtracking paths.
- Add project-level allow-lists for intentionally external equation symbols.
- Add optional generated-Verilog lint integration with Verilator or Verible.
