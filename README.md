# Generala Lab I — duplicate final snapshot

> A one-commit 2020 export of the Generala university project. It is preserved as a historical snapshot, not as the canonical or actively maintained repository.

## Canonical history

The fuller history lives in **[`pabloprogramando/Lab1-Pablo`](https://github.com/pabloprogramando/Lab1-Pablo)**.

All eight blobs in this repository are already present at the same paths in `Lab1-Pablo`. No unique source blob was found during the repository-organization review.

## What the snapshot contains

- C++ source for one-player and two-player Generala;
- dice and scoring functions;
- console rendering through `rlutil.h`;
- a Code::Blocks project;
- historical compiled artifacts.

## Known limitations

- `main.cpp` includes `FUNCIONES_GENERALA.H`, while this repository tracks only `FUNCIONES_GENERALA.h`; that mismatch can fail on case-sensitive filesystems.
- `.exe`, `.o`, `.depend` and `.layout` artifacts are versioned.
- no automated tests, CI, reproducible toolchain instructions or project-level license were observed.
- no build or runtime verification was performed during this documentation review.

## Preservation policy

- Do not start new development in this duplicate export.
- Use `Lab1-Pablo` when historical commit context is needed.
- Keep this repository only as a final-snapshot reference.
- Archive it after human review; do not delete the history.

## License

No project-level license is currently declared. All rights remain with the repository owner unless a license is added.
