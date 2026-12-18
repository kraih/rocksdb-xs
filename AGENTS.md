# RocksDB::XS

Read `docs/Design.md` before changing or auditing the C code.

- Before reporting or fixing surprising RocksDB behavior, apply "When to add a guard" in `docs/Design.md`. What does not
  pass those rules is not a finding. Say which rule a new guard passes and how.
- Behavior already described in `docs/Design.md` or the POD is a decision, not a bug.
- Bugs in our own code are always findings.
- `prove -b xt/random.t` compares random operations with a model. `docs/Design.md`, "Testing", explains how to repeat a
  failing seed and run more of them. When looking for bugs, run new seeds before reading code.
