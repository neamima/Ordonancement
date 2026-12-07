# CPU Scheduling Simulator

A command-line simulator of CPU scheduling algorithms, written in C. It reads a list of processes from a text file, runs the chosen algorithm and displays the result as a table and as a Gantt chart you can step through.

## Algorithms

| Algorithm | Description |
|---|---|
| **FIFO** | First In, First Out: processes run in order of arrival |
| **SJF** | Shortest Job First: the shortest available process runs first |
| **RR** | Round Robin: each process runs for a time quantum `r`, then goes back to the queue |

## Build

```bash
cd src
make
```

This produces `main.exe`. Use `make clean` to remove build files.

## Usage

```bash
./main.exe <processes_file>
```

Then choose the algorithm (`1` FIFO, `2` SJF, `3` RR; for RR you also enter the quantum `r`).

Navigate the Gantt chart step by step:

| Key | Action |
|---|---|
| `s` | next step |
| `p` | previous step |
| `d` | go to the start |
| `f` | go to the end |
| `q` | quit |

## Input file format

One process per line: `name,arrival_time,duration`. Lines starting with `//` are comments.

```text
// name,arrival,duration
P1,0,5
P2,1,3
P3,2,8
```

## Project structure

```text
include/ord.h            data structures (process, linked list, matrix)
src/ord.c                list handling, file parsing, display
src/algorithme/FIFO/     FIFO algorithm
src/algorithme/SJF/      SJF algorithm
src/algorithme/RR/       Round Robin algorithm
src/main.c               menu and step-by-step navigation
```
