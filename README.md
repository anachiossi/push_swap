*This project has been created as part of the 42 curriculum by anade-mo, gsantoni.*

# push_swap

Sorts a list of integers using two stacks and eleven operations, and prints the
operations it used. It measures how disordered the input is and picks an
algorithm from the size and the disorder.

![push_swap sorting 100 numbers, seen in the push_swap_toolkit visualizer](docs/visualizer.gif)

*Seen in the visualizer of [push_swap_toolkit](https://github.com/anachiossi/push_swap_toolkit).*

## Instructions

```bash
make          # builds push_swap
make bonus    # builds checker
make clean    # removes the object files
make fclean   # also removes the programs
make re       # fclean, then make
```

Give it the numbers as separate arguments:

```bash
ARG="42 7 -3 19 0 88 5"
./push_swap $ARG                     # prints the operations, one per line
./push_swap $ARG | ./checker $ARG    # OK if they really sort the list
./push_swap --bench $ARG             # prints a report instead
```

![push_swap, the checker and the bench report in a terminal](docs/terminal.png)

A value that isn't an integer, doesn't fit in an `int`, or appears twice prints `Error`.

## Operations

| Operation | What it does |
|---|---|
| `sa` `sb` `ss` | swap the first two elements of a, of b, of both |
| `pa` `pb` | push the top of b onto a, the top of a onto b |
| `ra` `rb` `rr` | rotate a, b, both: the first element becomes the last |
| `rra` `rrb` `rrr` | reverse rotate a, b, both: the last element becomes the first |

## Algorithms

| Flag | Algorithm | Class | File |
|---|---|---|---|
| `--simple` | selection sort | O(n²) | `sort_selection.c` |
| `--medium` | chunk sort, chunks of √n | O(n√n) | `sort_chunk.c` |
| `--complex` | radix sort on the ranks | O(n log n) | `sort_radix.c` |
| `--adaptive` (default) | chooses one of the three | | `dispatcher.c` |

Disorder is the share of pairs that are in the wrong order: 0 is sorted, 1 is reversed.
How `--adaptive` chooses:

| Size | Selection | Otherwise |
|---|---|---|
| up to 100 | always | |
| 101 to 150 | disorder ≤ 0.15 or ≥ 0.85 | chunk |
| 151 to 200 | disorder ≤ 0.10 or ≥ 0.90 | chunk |
| 201 to 300 | disorder ≤ 0.05 or ≥ 0.95 | radix |
| over 300 | | radix |

A fully reversed list has a routine of its own.

## Measured

![Worst-case operations against input size for the four modes](out/ps_bigo.png)

More graphs and the raw data are in [`out/`](out), made with push_swap_toolkit.
