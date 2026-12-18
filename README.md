# Weighted set cover: greedy vs exact search

A Python comparison of two ways to solve the weighted set cover problem: pick the cheapest group of subsets that together cover every element.

- `GreedyImplement.py` repeatedly picks the subset that covers the most new elements per unit of cost. It is fast and gives an approximate answer.
- `BnBImplement.py` searches every combination of subsets for the cheapest cover. It always finds the best answer, but the work doubles with each extra subset, so it only finishes on small inputs.

Both scripts use random subsets and costs with a fixed seed (42), so every run gets the same inputs. They try universes of 20, 200 and 2,000 elements and print the cover, the total cost and the time taken for each. The exact search only completes the smallest size in practice. `memory_profiler` reports memory use line by line.

## Run it

```sh
pip install memory_profiler
python GreedyImplement.py
python BnBImplement.py
```
