# CPSC 335 Final Project Report

**ShipSmart**: Casey Akers & Dapinder Sidhu

## 1. Team and project
- **Project option:** ShipSmart
- **Student A (Parts 1, 2, 3, 7):** Casey Akers
- **Student B (Parts 4, 5, 6):** Dapinder Sidhu
- **Why we chose this project:** Same-day delivery is a planning problem almost everyone has seen from the customer side, so it was the easiest story to follow. Loading a van under a weight limit maps directly onto the 0/1 knapsack problem, and ShipSmart's data shows a clear gap between greedy and dynamic programming. A delivery van visiting every stop is also the textbook example of the Traveling Salesman Problem.

## 2. Links
- **Live app (Streamlit Community Cloud):** https://shipsmart-cpsc335.streamlit.app
- **GitHub repository:** https://github.com/AkersC/shipsmart-cpsc335

## 3. Self-check result

![check_project.py output](check_project.png)

All 8 parts pass the self-check (8 of 8), the rules check reports no banned built-in shortcuts, and all 9 public tests (`pytest`) pass.

## 4. Big-O table

| Part | Function           | Time complexity      | One sentence: why                                                                                                    |
| ---- | ------------------ | -------------------- | -------------------------------------------------------------------------------------------------------------------- |
| 1    | build_index        | O(n) expected        | One pass over the records, and each dict/set lookup and insert is O(1) on average.                                   |
| 2    | merge_sort         | O(n log n)           | The list is halved about log n times, and each level merges all n items once.                                        |
| 2    | lower_bound        | O(log n)             | The search range [lo, hi) is cut in half every iteration.                                                            |
| 3    | MinHeap.push / pop | O(log n)             | The heap is a complete binary tree about log n levels tall, and bubbling up or down moves one level per swap.        |
| 4    | greedy_select      | O(n log n)           | Sorting items by value/weight with merge_sort dominates; the selection pass afterward is O(n).                       |
| 5    | dp_select          | O(n · capacity)      | The table has (n+1) × (capacity+1) cells, each filled in O(1), and the walk-back is O(n).                            |
| 6    | bfs_reachable      | O(V + E)             | Each node is enqueued at most once and each edge is checked a constant number of times.                              |
| 6    | dijkstra           | O((V + E) log V)     | Each edge relaxation can push onto the min-heap, and each push or pop costs O(log V).                                |
| 6    | mst_kruskal        | O(E log E)           | Sorting the edges with merge_sort dominates; the union-find checks are cheap in comparison.                          |
| 7    | kmp_search         | O(n + m)             | Building the failure table is O(m), and the scan never moves backward in the text, so it is O(n).                    |
| 8    | tour_brute_force   | O(n! · n)            | It tries all n! orders of the stops, and summing each tour costs O(n).                                               |
| 8    | tour_heuristic     | O(n²) per 2-opt pass | Nearest neighbor is O(n²), and each 2-opt pass tries O(n²) segment reversals; passes repeat until no reversal helps. |

## 5. Doubling test (Speed report tab)

### Test 1: `merge_sort` (n = number of items)

| n | seconds | ratio vs previous |
|---|---|---|
| 2,000 | 0.0046 | — |
| 4,000 | 0.0105 | 2.29 |
| 8,000 | 0.0224 | 2.14 |
| 16,000 | 0.0446 | 1.99 |
| 32,000 | 0.0959 | 2.15 |

![merge_sort doubling test from the Speed report tab](merge_sort.png)

- **Ratio when n doubles:** about 2.0–2.3, averaging around 2.14.
- **Does it match the Big-O?** Yes. For O(n log n), doubling n should multiply the time by 2 × log(2n)/log(n), which is a little more than 2 (about 2.1 at these sizes). Linear time would give exactly 2 and quadratic would give 4. Our ratios average just above 2, matching O(n log n). The run-to-run variation (1.99 to 2.29) is timing noise from the operating system and Python's memory management, which matters more for runs this short.

### Test 2: `dp_select` (n = van capacity, 40 items)

| capacity | seconds | ratio vs previous |
|---|---|---|
| 250 | 0.0021 | — |
| 500 | 0.0046 | 2.19 |
| 1,000 | 0.0091 | 1.95 |
| 2,000 | 0.0187 | 2.06 |
| 4,000 | 0.0382 | 2.04 |

![dp_select doubling test from the Speed report tab](dp_select.png)

- **Ratio when capacity doubles:** about 1.95–2.19, averaging around 2.06.
- **Does it match the Big-O?** Yes. DP is O(n · capacity), and the number of items is fixed at 40, so the time should grow linearly with capacity: doubling the capacity doubles the number of table cells, giving a ratio of about 2. Our ratios stay very close to 2, and the plot is a straight line.

### Additional test: `kmp_search` (n = text length, pattern "abbab")

| n | seconds | ratio vs previous |
|---|---|---|
| 20,000 | 0.0027 | — |
| 40,000 | 0.0059 | 2.14 |
| 80,000 | 0.0121 | 2.06 |
| 160,000 | 0.0320 | 2.65 |
| 320,000 | 0.0425 | 1.33 |

![kmp_search doubling test from the Speed report tab](kmp_search.png)

- **Ratio when n doubles:** about 2 for the first three steps, then 2.65 and 1.33.
- **Does it match the Big-O?** Mostly. KMP is O(n + m), and with a fixed 5-character pattern it should be linear in n (ratio about 2), which the first steps show. The 2.65 and 1.33 pair is timing noise: the 160,000 run was likely slowed by something else on the machine (garbage collection, CPU frequency changes or another process), which made that step look too slow and the next step look too fast. Across the whole range, the time grew about 15.7× when n grew 16× (0.0027 s → 0.0425 s), which matches linear time.

## 6. Greedy vs dynamic programming
**Setting:** "Load one van" tab with the default van weight limit of **48 kg** and the default **15 candidate orders** (the top 15 from the priority queue).

| Method | Delivery value | Weight used |
|---|---|---|
| **Greedy** | **238** | 42 of 48 kg |
| **DP (optimal)** | **273** | 48 of 48 kg |

DP gets **35 more delivery value (about 15% more)**.

**Why greedy's choice was worse:** Greedy sorts by value per kg and takes everything that still fits. It first takes four small, high-ratio orders (SS-618012, SS-921057, SS-648395 and SS-570299, 22 kg total). It then takes **SS-474604** (14 kg, value 49, ratio 3.5), which brings the van to 36 kg. Now the more valuable **SS-458902** (26 kg, value 89, ratio 3.42) no longer fits, even though its ratio was only slightly lower. Greedy fills the leftover space with a low-value order (SS-379187, 6 kg, value 5) and leaves 6 kg empty. DP considers every combination: it skips SS-474604 and takes SS-458902 instead, which uses the full 48 kg and gains 35 value. Greedy commits to the locally best ratio and never reconsiders, so it can waste capacity. DP checks every capacity for every item, so it finds the best mix.

## 7. The NP-hard part

- **Up to how many stops does brute force finish in under 5 seconds?** **9 stops** (about 0.5 s). On the same machine, 10 stops took about 5.8 s. Each extra stop multiplies the work by roughly the new number of stops (8 stops ≈ 0.08 s, 9 ≈ 0.49 s, 10 ≈ 5.8 s). The app caps brute force at 9 stops for this reason.
- **How far was the heuristic from the exact answer?** With the app's default 7 stops (Imperial Hwy Shops, College Park, Hillcrest, Sunset Row, Northpoint, Harbor Plaza, Westgate), the heuristic found the **exact optimum**: both report **94 minutes**, and the app shows "heuristic found the optimum" (screenshot below). The heuristic is not always perfect, though. For the stops Lakeview, Maple Court, Sunset Row, Eastside Market, Hillcrest, Riverbend and Harbor Plaza, brute force found a **94-minute** tour while the heuristic found **106 minutes**, about **12.8% longer**. Across 400 random stop sets of 5–8 stops, the heuristic matched the optimum in 368 (92%).
- **Why can't we use brute force for 50 stops?** Brute force checks every order of the stops, which is n! tours. For 50 stops that is 50! ≈ 3 × 10⁶⁴ tours, far more than any computer could check in the lifetime of the universe, when 10 stops already takes several seconds. TSP is NP-hard, meaning no known algorithm finds the exact answer in polynomial time. Real routing therefore uses heuristics like nearest neighbor + 2-opt, which run in polynomial time and usually land within a few percent of the best tour.

![Route optimizer: heuristic vs brute force at 7 stops](route_optimizer.png)

## 8. Limitations
1. **Drive times are fixed and simulated.** The road network uses constant drive minutes, so routes ignore real traffic, time of day and road closures beyond the single blocked link in the BFS check. Real delivery routing would need live travel times.
2. **Van loading ignores deadlines.** The greedy and DP planners only maximize delivery value under a weight limit. They don't account for delivery deadlines, express status, or whether the chosen orders can all be reached in time on one route. A real planner would combine loading and routing, which makes the problem even harder.

## 9. Contributions
**Casey Akers (Student A):** I implemented Part 1 (`build_index`), Part 2 (`merge_sort` and `lower_bound`), Part 3 (`MinHeap`), Part 7 (`kmp_search` with the `build_fail` helper), and both Part 8 tour functions. I wrote Parts 2 and 3 first because greedy, Kruskal and Dijkstra depend on them. Beyond `check_project.py`, I tested my functions on edge cases (empty inputs, ties, popping a one-item heap, overlapping KMP matches) and with randomized stress tests against reference answers. I also set up the GitHub repository and deployed the app on Streamlit Community Cloud.

**Dapinder Sidhu (Student B):** I implemented Part 4 ('greedy_select'), Part 5 ('dp_select'), and Part 6 ('bfs_reachable', 'dijkstra', and 'mst_kruskal'). at capacity 6, greedy scored 6, DP scored 8 with ["b","c"]. I ran the checker until my parts passed, and I caught and fixed real bugs along the way.
