# Legacy Fizzim Concepts

This page captures important concepts from the original Fizzim tutorial PDF and
maps them into the current Fizzim 2.0 workflow. It is intentionally a compact
reference rather than a replacement for the historical tutorial.

## Attribute-Driven Diagrams

Fizzim diagrams are built around attributes. Inputs, outputs, state machine
settings, state behavior, and transition behavior are all stored as attributes
in the `.fzm` file.

Global attribute definitions control what appears on individual states and
transitions. For example, an output created in the global `Outputs` or
`Internals` pane becomes an attribute that can be assigned on states or, for
transition actions, on transitions.

Common attribute fields:

- `Name` is the signal, setting, or attribute name.
- `Default Value` is used when an individual object leaves that value blank.
- `Visibility` controls whether the value is shown on the canvas.
- `Type` controls backend behavior for outputs and special attributes.
- `Comment` can be emitted into generated code or displayed on the diagram.
- `Color` controls canvas text color.
- `UserAtts` stores backend-oriented per-object metadata.

The GUI has special display rules for some attributes. Transition equations are
shown without the leading `equation =` text, combinational assignments display
with `=`, and registered assignments display with `<=`.

## Output Types

Fizzim's original output model is still important:

- `comb` outputs are combinational outputs. These are useful for Mealy-style
  outputs that may depend on current state and inputs.
- `statebit` outputs are registered outputs that may be encoded directly into
  the FSM state vector when using HEROS encoding.
- `regdp` outputs are registered datapath outputs. They are emitted as separate
  registers rather than packed into the state vector.

Fizzim 2.0 adds an `Internals` pane for signals that should behave like outputs
inside the FSM but should not appear in the module port list. Internals are a
friendlier front end for the legacy `suppress_portlist` behavior.

Transition actions are the preferred Fizzim 2.0 way to create one-cycle `regdp`
assignments on a transition. The legacy workaround was to write destination-state
logic using expressions such as `nextstate == SOME_STATE`.

## Encodings

The backend supports two main state encoding styles.

`HEROS` is the default legacy encoding style. It uses a dense binary state code
and can pack `statebit` registered outputs into the state vector to reduce flop
count. If two states need the same packed output values, the backend adds extra
state bits as needed to keep the states unique.

`onehot` uses one state bit per state. It typically costs more flops but can
produce simpler combinational next-state logic. In one-hot mode, registered
outputs are generated in a datapath block because they cannot be packed into a
dense state vector.

Some advanced features are encoding-specific. For example, gray-coded
transitions are a HEROS-oriented feature and are not available for one-hot
encoding.

## Reset And Default Behavior

Important state machine attributes include:

- `clock_signal`
- `clock_edge`
- `reset_signal`
- `reset_edge`
- `reset_state`
- `implied_loopback`
- `default_state_is_x`

Fizzim 2.0 defaults new diagrams to `posedge clk`, `negedge rst_l`, and
`implied_loopback`.

`implied_loopback` makes the next-state default hold the current state. This is
convenient and avoids writing explicit self-loop transitions everywhere.

`default_state_is_x` makes the combinational next-state default unknown. This
can expose missing transition coverage during simulation, but it should be used
intentionally.

## Transition Priority

Transition priority is an ordered `if`/`else` decision. Lower numeric priorities
are tested first. An equation of `1` is treated as the unconditional fallback
and is normally lowest priority.

Fizzim 2.0 automates inherited/default priority assignment but preserves
priorities you edit manually. The default/implied priority is `1000`; those
labels are hidden on the canvas. Manually edited priorities are local to that
transition and remain visible when their `Visibility` setting makes them
non-default.

For forks and state groups, the generated code is normalized into ordinary
state-to-state transitions before backend code generation:

- state-group exits are expanded to child states,
- state-group entries resolve to a real default entry state,
- forks combine the incoming equation with each outgoing branch equation,
- lower-priority branches hidden behind an unconditional branch are pruned.

## Advanced Backend Features

The legacy backend also supports several advanced controls:

- custom state encodings and explicit state value mapping,
- stubs for incomplete or externally-defined logic,
- parameters,
- inserted code snippets at supported backend locations,
- inserted comments,
- Verilog preprocessor text such as include files and defines,
- forced state vector handling,
- suppressed module ports,
- unknown-state handling,
- line splitting in long free text or equations,
- warning controls,
- backend option attributes,
- minimum backend revision checks,
- SystemVerilog output,
- VHDL output.

Most users should start with the GUI features documented in
[Modeling Features](Modeling-Features) and only reach for these controls when
they need compatibility with existing legacy diagrams or a specific code style.

## GUI Workflow Notes

The original workflow still mostly applies:

- Right-click blank canvas space to create diagram objects.
- Right-click an object to access object-specific commands.
- Double-click a state, fork, transition, or state group to edit properties.
- Use undo and redo for editing mistakes.
- Route transitions by moving endpoints and bend points.
- Move transition labels independently when the automatic placement needs help.
- Use multiple pages to organize large state machines without changing generated
  HDL behavior.

Fizzim 2.0 updates this workflow with zooming, fit-to-diagram, panning,
multi-select, state groups, forks, transition actions, lint highlights, recent
files, and a more programmer-friendly monospaced canvas font.
