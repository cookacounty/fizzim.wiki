# Legacy Documentation

The repository includes legacy Fizzim material for reference:

```text
testcases/tb/legacy/
```

Important files:

- `fizzim_5_20.pl` - pinned legacy backend used by the regression flow.
- `FizzimGui_5_20.java` - legacy GUI source kept for reference.
- `fizzim_tutorial_20160423.pdf` - original tutorial/full documentation PDF
  supplied for historical context.

The PDF is useful when comparing Fizzim 2.0 behavior against original Fizzim
concepts, file format expectations, or older GUI workflows. Fizzim 2.0 wiki
pages should be treated as the current documentation for new features.

The extracted tutorial text has also been condensed into:

- [Legacy Fizzim Concepts](Legacy-Fizzim-Concepts)

That page captures the practical legacy details most likely to matter when
maintaining older diagrams: attribute mechanics, output types, state encodings,
transition priority, reset/default behavior, backend options, comments,
parameters, includes, warning controls, and HDL output modes.

Repository link:

https://github.com/cookacounty/fizzim/tree/master/testcases/tb/legacy
