# Changelog

All notable changes to this project are documented here. This project follows [Semantic Versioning](https://semver.org/).

## [0.1.1] - 2026-12-27

### Fixed

- `addCost(undefined)` no longer turns the running cost into `NaN`, which switched `maxCost` off for the rest of the run. `undefined` counts as no cost, and `NaN` throws a `TypeError`.
- `stale` always warns before it stops, also when parallel calls report several results at once.
- `Map`, `Set` and `URL` values in arguments and results are compared by content. They all looked the same, so different calls counted as repeats.

## [0.1.0] - 2026-10-31

### Added

- `createLoopGuard(options)` with `check()`, `result()`, `addCost()`, `stats()` and `reset()`.
- Pattern checks for repeated calls, cycles and stale results, each warning first and then stopping.
- Hard limits on steps, time and cost, with one warning near each limit.
- `warn` and `stop` verdicts carry text written to be fed back to the model.
