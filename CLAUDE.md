# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project Overview

An interactive Python GUI application that visualizes Multi-Armed Bandit (MAB) algorithms. Users can manually pull slot machine arms or watch algorithms play automatically, with live plots of cumulative rewards, regret, and algorithm-specific statistics.

## Running the Application

```bash
python -m game_core
```

This launches the PySimpleGUI menu window. From there you can play manually or open simulation mode.

## Dependencies

```bash
pip install -r requirements.txt
```

Key dependencies: PySimpleGUI, matplotlib, numpy, scipy, Pillow, seaborn

## Formatting

```bash
black --line-length 120 .
```

Configured in `pyproject.toml` targeting Python 3.7.

## Architecture

The codebase has three layers that compose via multiple inheritance:

**`game_core/statistic/`** — Core MAB domain model
- `distribution.py`: Distribution ABCs and implementations (Bernoulli, Gaussian, Beta) used as arm reward distributions
- `mab.py`: `MABProblem` — holds arms (distributions), tracks all play history, computes cumulative reward and regret. Default setup is 3 Bernoulli arms with p=0.2, 0.4, 0.8

**`game_core/algorithm/`** — MAB algorithm implementations
- `base_algorithm.py`: `MABAlgorithm` ABC with `select_arm()` interface; also contains `RandomAlgorithm`
- Implementations: `ThompsonSampling`, `UpperConfidenceBound1`, `UpperConfidenceBound1Tuned`, `EpsilonGreedy` (stub)
- Each algorithm operates on a `MABProblem` instance and provides `plot_stats()` for visualization

**`game_core/gui/`** — PySimpleGUI interface (composed via mixins)
- `base_gui.py`: `BaseGUIABC` — menu/play window lifecycle and event loop
- `bmab_gui.py`: `BarcelonaMabGUI` / `BarcelonaMABGUINewLayout` — slot machine UI with arm buttons and reward display
- `simulating_gui.py`: `SimulatingGUIMixinABC` / `AlgorithmEmployingSimulatingGUIMixin` — auto-play simulation with live matplotlib plots (cumulative rewards, regret, algorithm stats)
- `__init__.py`: Final composed class `BarcelonaMABAlgorithmSimulatingGUI(AlgorithmEmployingSimulatingGUIMixin, BarcelonaMABGUINewLayout)` — this is the app entry point class

The GUI classes use **cooperative multiple inheritance** (MRO matters). `BarcelonaMABAlgorithmSimulatingGUI` combines the algorithm simulation mixin with the slot machine UI layout.

## Available Algorithms

Registered in `AlgorithmEmployingSimulatingGUIMixin.algorithm_class_dict`:
- `thompson_sampling` (default), `ucb_1`, `ucb_1_tuned`, `random_policy`, `epsilon_greedy` (stub — not implemented)