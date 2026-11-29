# Library changelog

Factories pin a release in `factory.yaml` (`library: X.Y.Z`). A release is the git tag
`library-vX.Y.Z`. `library/` on `main` is the next release. To upgrade a factory, open a PR
that changes only its pin, so each factory adopts library changes deliberately.

## 0.2.0

- `checks/rocket-milestones.yaml` moves to checks schema `1.1.0`, which drops the raw-Lua
  criterion.
- `automation-ratio` was a `lua` placeholder that always returned `done = false`. It now uses
  `machine_share`: at least 90% of the six vanilla science packs made in the last ten minutes
  are machine-made. The share is one share over all six packs together, so a pack the factory
  never makes fails nothing (factorio-claude contract v1).

## 0.1.0

- `checks/rocket-milestones.yaml`: the 9 rocket milestones used by the factorio-claude pilots.
