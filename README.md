# 6-puzzle

A small Python program that solves the 6-puzzle (a 2x3 sliding puzzle) with three uninformed
search algorithms, and compares how much work each one does.

The goal state is:

    0 1 2
    5 4 3

`0` is the blank square. Each move slides a neighbouring tile into it.

## Run

Python 3 only, no dependencies:

```sh
python main.py
```

It prints the path found by each algorithm, its length, the number of nodes created and the time.

## Results

From the start state in `main.py` (`1 4 2 / 5 3 0`):

| Algorithm | Nodes created | Path length |
|---|---:|---:|
| Breadth-first search | 12 | 3 |
| Depth-first search | 454 | 163 |
| Iterative deepening search | 10 | 3 |

Breadth-first search always finds a shortest path. Depth-first search finds a solution, but a very
long one, because it follows each branch to the end before trying another. The iterative deepening
count covers its last iteration only.

## How it works

- `expand` creates the children of a state, one for each legal move of the blank square.
- The queue is a linked list written by hand. Breadth-first search adds at the back, depth-first
  search at the front.
- States already visited are skipped.
- A search stops after about 1000 states (`MAX_MEMORY`).

To try another puzzle, change `temp_state` in `main.py`, or use `random_6_puzzle()`. Half of all
random states cannot be solved.
