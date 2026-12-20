# RailMind

**Thirty trains, six tracks, one station. Which train goes where, and who waits?**

RailMind (Rail Mitra) answers that with constraint programming. It gives every train a track and a start time, never puts two trains on one track at once, and makes the least important trains absorb the delay. Built for a Smart India Hackathon (SIH) problem.

![Gantt chart of 30 trains across six tracks](gantt_schedule.png)

*The saved schedule. Each bar is one train holding a track, and the gaps include the safety buffer.*

## What it gets right

The same 30 trains, scheduled by the solver and by plain first come, first served (FCFS). Delays in minutes, from the saved run in `TRAIN.ipynb`:

| Train type | Trains | Solver, average | FCFS, average | Solver, longest | FCFS, longest |
|---|---|---|---|---|---|
| Express | 6 | **0.33** | 4.17 | 1 | 5 |
| Passenger | 8 | **0.25** | 4.12 | 2 | 8 |
| Special | 8 | 4.38 | 3.38 | 19 | 6 |
| Freight | 8 | 14.75 | 5.12 | 30 | 9 |
| All | 30 | 5.23 | 4.20 | 30 | 9 |

Express and passenger trains hardly wait. Freight pays for it, and the average over all trains is a little higher than FCFS. That is the trade the solver is asked to make.

No two trains overlap on a track, and none starts before it arrives.

## How it works

1. **Read** 30 trains from `station_trains_30.csv`: arrival, departure, type, priority, current delay, direction.
2. **Work out** how long each train holds a track: approach, stop, exit and train length, plus a safety buffer that grows with how late the train already is.
3. **Solve** with Google OR-Tools CP-SAT. Each train gets exactly one track that allows its direction.
4. **Save** the schedule, the delay and track use figures, and draw the charts.

| Track | Direction |
|---|---|
| A | Top to bottom |
| E | Bottom to top |
| B, C, D | Both |
| Loop | Both, with a small penalty so it is used for overflow |

The solver minimises total delay, weighted by train type: express 100, passenger 50, special 20, freight 10.

## Run it

```
pip install ortools pandas matplotlib jinja2 notebook
jupyter notebook TRAIN.ipynb
```

Run all cells. It takes about 30 seconds and overwrites `scheduled_output.csv` and `kpi_summary.csv`.

## Good to know

- The solver stops after 30 seconds with the best schedule it has found, so the numbers change a little from run to run.
- Both schedules use the same track times and safety buffers, so the comparison is like for like.
- Platforms are checked for being open and long enough, but trains are assigned to tracks, not to platforms.
- It plans one station from a file. It is not connected to live train data.

## What is in here

| File | What it is |
|---|---|
| `TRAIN.ipynb` | The project: data, baseline, solver, charts |
| `station_trains_30.csv` | The 30 trains |
| `scheduled_output.csv`, `kpi_summary.csv` | The saved result |
| `prototyprRM.ipynb` | Earlier version whose first come, first served baseline closes track D for 20 minutes |
| `RailXFirst.ipynb`, `train_dispatcher.ipynb` | Earlier experiments, kept for history |
| `sim.ipynb` | A small SimPy queue example, not part of the scheduler |
| PDF files | Exported charts |

**Stack:** Python, OR-Tools CP-SAT, pandas, matplotlib
