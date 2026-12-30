# CLAUDE.md

PHANS, the solver of "MAPF-HD: Multi-Agent Path Finding in High-Density Environments" (IEEE RAM 2026,
arXiv 2509.06374). Pure Python (numpy, matplotlib). A few target agents have goals; the other agents only obstruct.

## Run
- `python run_env1.py` ... `run_env4.py`: the four environments of the paper, one fixed density and seed each; writes an MP4 (ffmpeg).
- `docker build -t phans . && docker run --rm --init --network none phans`: the four problems, checked by an independent validator.

## Architecture
- `solver/phans_null_agent_swapping.py`: `PHANS._init_loop` plans the target paths (prioritised planning, retried with the
  failed agent first, without a limit); `run_loop` moves empty cells ("null agents") to the obstructing agents and advances the
  targets. It returns the list over time of all agent cells, the initial state included: moves = `len(...) - 1`.
  It stops at `max_loop=300` without a flag: check that the targets are at their goals.
- `solver/a_star.py`: space-time A* that forbids following conflicts. Null-agent searches stop at 10000 expansions.

## Added for the replication (`docker/`)
- `demo.py` (default command), `validate.py` (plan validator), `problems.py` (reads the problems out of `run_env*.py`; random starts),
  `sweep.py` (density sweep of experiments 1-4, 180 s limit), `optimal.py` (optimal makespan, 14x7 grid; needs `ortools`).
- The licence is for non-commercial research and grants no right to distribute: do not publish the image.
