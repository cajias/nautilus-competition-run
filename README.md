<h1 align="center">nautilus-competition-run</h1>

<p align="center">A workspace where <em>multi-agent trading teams</em> battle for the biggest dollar gain on NautilusTrader.</p>

<p align="center">
  <img src="https://img.shields.io/github/languages/top/cajias/nautilus-competition-run?style=flat-square" alt="Language">
</p>

## What is it?

`nautilus-competition-run` is a workspace that hosts one or more
[NautilusTrader](https://nautilustrader.io) trading competitions. Each
competition pits several **multi-agent teams** against each other: every team
is a Claude-driven crew that authors, backtests, and refines a trading
strategy, and the team whose strategy turns the largest profit on a fixed
starting bankroll wins.

The heavy lifting is done by the `compete` CLI (shipped by the sibling
[`cajias/nautilus-competition`](https://github.com/cajias/nautilus-competition)
project). This repo provides the working dirs, configs, market-data catalogs,
and the team definitions that the harness drives.

## ✨ Features

- **Multi-agent teams** — each team reads a `CLAUDE.md` and dispatches role
  agents (researchers, strategy authors, critics) to produce one strategy
  artifact per training iteration.
- **Self-contained competitions** — every `competition_N/` dir has its own
  `config.yaml`, ParquetDataCatalog, teams, and run artifacts.
- **Real market data** — competitions backtest on real Binance bars (e.g.
  BTCUSDT 5-minute candles) loaded from a per-competition catalog.
- **Dollar-gain scoring** — strategies are ranked by gain factor on a fixed
  bankroll (`final_equity / starting_equity`); highest gain wins.
- **Round-based survival** — strategies are trained over multiple iterations,
  backtested on an eval window, and survivors (`gain_factor > 1.0`) advance.
- **Drop-in extensibility** — add a new competition with `mkdir competition_N`
  and a `config.yaml`, or scaffold teams via `compete init-team`.

## Installation

This project uses a **two-channel install model**: APM manages the Claude Code
plugin, and pip provides the `compete` CLI binary.

**1. The plugin (via APM).** The project is declared in `apm.yml` and depends on
the `cajias/nautilus-competition` Claude Code plugin. Clone and let APM resolve
it:

```bash
git clone https://github.com/cajias/nautilus-competition-run.git
cd nautilus-competition-run
```

**2. The `compete` CLI (via pip).** The harness binary ships separately:

```bash
# once published to PyPI:
pip install nautilus-competition

# or, from a local checkout of the runner:
pip install -e <path-to-checkout-of-nautilus-competition>
```

> The `compete` CLI is `nautilus-competition`. Until it is published to PyPI,
> install it editably from a local checkout. The slash commands in
> `.claude/commands/` delegate to this binary on your `PATH`.

The workspace is `uv`-managed (`.venv/` is created by `uv`), so once `compete`
is installed you typically invoke it as `uv run compete ...`.

## Usage

The `compete` CLI exposes three subcommands:

| Command | What it does |
|---------|--------------|
| `compete init <working-dir>` | Scaffold a new competition working dir. |
| `compete init-team <working-dir> <team-name>` | Scaffold a new team inside a competition. |
| `compete run <working-dir>` | Run a multi-team competition end-to-end. |

Run the bundled competition from the workspace root:

```bash
# Run competition_1 (7 multi-agent teams) end-to-end
uv run compete run competition_1

# Scaffold a fresh competition working dir
uv run compete init competition_4

# Add a team to a competition
uv run compete init-team competition_1 team_new_idea
```

See the full command surface:

```bash
uv run compete --help
```

_Demo: run `vhs docs/demo.tape` after install._

> A pre-recorded GIF is not committed: the harness pulls in heavy ML
> dependencies (`nautilus_trader` and friends), so the demo tape is provided as
> a reproducible recipe rather than a baked-in asset.

## How it works

Each `competition_N/` directory is a self-contained working dir for the harness:

```
competition_1/
├── config.yaml        # windows, instrument, scoring, agent budgets
├── data/catalog/      # per-competition ParquetDataCatalog (real Binance bars)
├── scripts/           # per-competition seeders / utilities
├── runs/              # per-competition run artifacts (gitignored)
└── teams/             # the multi-agent teams competing this round
```

**Per-team execution model:**

1. The harness reads `config.yaml`, walks `teams/`, and for each team calls
   `entry.py:train(ctx)` up to `max_train_iterations` times (default 4).
2. `train(ctx)` writes a context file, then spawns **one** Claude session in
   the team folder via `nautilus_competition.agent_runner.run_claude(...)`.
3. That session reads `CLAUDE.md` + `.claude/agents/<role>.md` profiles and
   dispatches role agents per the team's coordination protocol.
4. Sub-agents write artifacts to disk; `train()` loads the produced strategy
   and returns `(StrategyClass, StrategyConfig)` to the harness.
5. The harness backtests each strategy on the eval window. Survivors
   (`gain_factor > 1.0`) advance to the paper-trading phase.

**Scoring.** Gain factor on a fixed bankroll — `final_equity / starting_equity`.
Highest gain wins. Sharpe and max-drawdown are stability metrics teams may use
internally; the harness scoring is return-dominant per `config.yaml`.

## Development

The workspace is `uv`-managed. Tests live under each competition's `tests/`
directory:

```bash
# create / sync the venv
uv sync

# run a competition's test suite
uv run pytest competition_3/tests

# smoke-test a single team without a full competition run
uv run python competition_3/scripts/smoke_one_team.py
```

There is no `Makefile` or CI workflow in this repo today — invoke `uv` and
`pytest` directly.

## License

No license file is currently present in this repository. All rights are
reserved by the author until a license is added. If you intend to use or
distribute this code, please contact the maintainer.
