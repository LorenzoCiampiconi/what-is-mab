# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project Overview

An interactive Python GUI application that visualizes Multi-Armed Bandit (MAB) algorithms. Users can manually pull slot machine arms or watch algorithms play automatically, with live plots of cumulative rewards, regret, and algorithm-specific statistics.

## Development Commands

All development workflows use [go-task](https://taskfile.dev/):

```bash
task format          # ruff format + import sort
task check           # ruff lint + mypy type check
task test            # pytest with coverage
task deps-sync       # compile & install all deps (uses uv)
task deps-compile-all  # compile requirements/*.in → *.txt
task deps-upgrade-all  # upgrade all deps to latest
```

Run the app: `python -m game_core`

## Project Layout

```
src/game_core/       # source code (src layout, setuptools find)
test/                # pytest test suite
requirements/        # .in files compiled to .txt via uv
.githooks/           # pre-commit: auto-formats staged .py files
.github/workflows/   # GitHub Actions CI (lint, test, build)
```

## Architecture

Three layers composed via multiple inheritance:

**`src/game_core/statistic/`** — Core MAB domain model
- `distribution.py`: Distribution ABCs and implementations (Bernoulli, Gaussian, Beta) used as arm reward distributions
- `mab.py`: `MABProblem` — holds arms, tracks play history, computes cumulative reward and regret. Default: 3 Bernoulli arms (p=0.2, 0.4, 0.8)

**`src/game_core/algorithm/`** — MAB algorithm implementations
- `base_algorithm.py`: `MABAlgorithm` ABC with `select_arm()` interface; also `RandomAlgorithm`
- Implementations: `ThompsonSampling`, `UpperConfidenceBound1`, `UpperConfidenceBound1Tuned`, `EpsilonGreedy` (stub)

**`src/game_core/gui/`** — PySimpleGUI interface (composed via mixins)
- `base_gui.py`: `BaseGUIABC` — menu/play window lifecycle and event loop
- `bmab_gui.py`: `BarcelonaMabGUI` / `BarcelonaMABGUINewLayout` — slot machine UI
- `simulating_gui.py`: `SimulatingGUIMixinABC` / `AlgorithmEmployingSimulatingGUIMixin` — auto-play simulation with live matplotlib plots
- `__init__.py`: Final composed class `BarcelonaMABAlgorithmSimulatingGUI(AlgorithmEmployingSimulatingGUIMixin, BarcelonaMABGUINewLayout)` — entry point class

The GUI classes use **cooperative multiple inheritance** (MRO matters).

## Tooling

- **Formatting/Linting**: ruff (configured in pyproject.toml, replaces black)
- **Type checking**: mypy
- **Testing**: pytest + pytest-cov
- **Dependency management**: uv (pip compile/sync from requirements/*.in)
- **Task runner**: go-task (taskfile.yaml)
- **Git hooks**: `.githooks/pre-commit` auto-formats on commit. Install: `git config core.hooksPath .githooks`
