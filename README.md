# ShipSmart

**Same-day delivery planner for a local fulfillment center**, built for CPSC 335 (Algorithm Engineering) at CSUF.

**Live app:** https://shipsmart-cpsc335.streamlit.app

A warehouse has dozens of same-day orders and only a few vans. ShipSmart decides which orders to pack first, how to load a van for the most value, which zones get cut off when a road closes, and the shortest route for each van. Every decision comes from an algorithm we implemented from scratch, with no built-in sorting, heaps, binary search or string search.

*All data is simulated for learning.*

## Features

| Tab | What it does | Algorithm |
|---|---|---|
| 1 · Records & lookup | Look up any order by tracking number; flag duplicate tracking numbers | Hash table |
| 2 · Sort & search | Sort orders by deadline; find every order due at or after a time | Merge sort + binary search |
| 3 · Priority queue | Packing queue: express first, then earliest deadline, then highest value | Binary min-heap |
| 4–5 · Greedy vs DP | Load a van for the most delivery value under a weight limit, and show where greedy falls short | Greedy vs 0/1 knapsack (DP) |
| 6 · Routes & network | Fastest van routes, cheapest link network, zones cut off when a road closes | Dijkstra, Kruskal (MST), BFS |
| 7 · Text scan | Scan delivery notes for "gate code", "fragile", "call on arrival" | Knuth-Morris-Pratt |
| 8 · Route optimizer | Shortest delivery loop through all stops: exact vs fast | Brute-force TSP vs nearest neighbor + 2-opt |
| Speed report | Doubling tests that time each algorithm as the input grows | Empirical Big-O |

## Algorithms and complexity

| Part | Function | Time complexity |
|---|---|---|
| 1 | `build_index` | O(n) expected |
| 2 | `merge_sort`, `lower_bound` | O(n log n), O(log n) |
| 3 | `MinHeap` push / pop / peek | O(log n), O(log n), O(1) |
| 4 | `greedy_select` | O(n log n) |
| 5 | `dp_select` | O(n · capacity) |
| 6 | `bfs_reachable`, `dijkstra`, `mst_kruskal` | O(V + E), O((V + E) log V), O(E log E) |
| 7 | `kmp_search` | O(n + m) |
| 8 | `tour_brute_force`, `tour_heuristic` | O(n!), roughly O(n²) per 2-opt pass |

The rest of the app depends on these: greedy and Kruskal use our merge sort, and Dijkstra uses our min-heap. The route optimizer builds its distance table with one Dijkstra per stop.

## Run it locally

```bash
git clone https://github.com/AkersC/shipsmart-cpsc335.git
cd shipsmart-cpsc335
python -m venv .venv
source .venv/bin/activate        # Windows: .venv\Scripts\activate
pip install -r requirements.txt
streamlit run app.py             # opens at http://localhost:8501
```

Other commands:

```bash
python check_project.py          # self-check of all 8 parts
python main.py --demo            # every part, printed in the terminal
pytest                           # public tests
```

## Project structure

| File | Purpose |
|---|---|
| `core.py` | The algorithm engine, Parts 1–8 (our implementation) |
| `app.py` | Streamlit app, one tab per part |
| `theme.py`, `glue.py` | ShipSmart data mapping and helpers |
| `data/orders.json` | Simulated orders, zones and road network |
| `check_project.py`, `tests/` | Self-check and tests |

## Team

| Member | Parts |
|---|---|
| **Casey Akers** | Part 1 hash table, Part 2 merge sort + binary search, Part 3 min-heap, Part 7 KMP, Part 8 route optimizer, repo setup and deployment |
| **Dapinder Sidhu** | Part 4 greedy, Part 5 dynamic programming, Part 6 BFS / Dijkstra / Kruskal |

Built with Python and [Streamlit](https://streamlit.io).
