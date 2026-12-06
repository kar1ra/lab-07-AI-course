# DECOMPOSITION — the task in named parts, before any code
The task: given the shop, obtain an ordering policy by each of three routes (order-up-to sweep, value iteration, Q-learning), score all three by one rule, see what changes when one condition of the shop changes, and recommend one route in writing.

1. The subproblems
#	Subproblem	What it does
A	Shop and scoring rule	Defines the shop (stock, orders, demand, prices, delivery fee K) and score_policy: the exact expected discounted return of any policy from stock 5, endless shop, γ = 0.95. Every route is judged by it.
B	Route 1: order-up-to sweep	Needs only a simulator. Simulates each level S = 0..10 and returns the level that did best.
C	Route 2: value iteration	Needs the model (P, R). Repeats the Bellman backup until V settles, returns the optimal policy and the optimum score.
D	Route 3: Q-learning	Needs only experienced days. Chooses an order (ε-greedy), observes a day, updates one table entry; returns the greedy policy.
E	Comparison and regret	Runs B, C, D on the same shop, γ and ten seeds; computes regret = optimum − score and the cost (days, backups, seconds).
F	Changing one condition	Repeats E with a delivery fee K > 0 (chosen from a sweep over K) and with equal day budgets for B and D.
G	Recommendation	Turns the numbers from E and F into a written choice for a named kind of shop manager.

Overlap and completeness. A is used by everything but does nothing else (it is the only place that defines the shop and the score), so no route re-implements scoring. B, C, D differ in what they are allowed to know (simulator / model / days only), and that is the only difference: nothing is shared between them except A. E and F only compare; G only writes. A reader can check completeness by following the task sentence: "obtain a policy by each of three routes" = B, C, D; "score by one rule" = A; "see what changes when one condition changes" = F; "recommend in writing" = G; E is what connects scoring to comparing. Nothing is counted twice because each part has one owner of its output.

Smaller set? E and F could be merged (F is E on a different shop). I kept them apart because F also changes the budget (equal days), which E does not, and because the fee changes the shop and therefore the optimum, which has to be recomputed. B, C, D cannot be merged: they have different inputs, which is the point of the lab.

2. Inputs, outputs and data flow
Part	Input	Output
A	ShopParams (ints/floats, demand_probs tuple of 7 floats, order_fixed_cost), a policy (array (11 states, 11 orders) of probabilities), γ (float < 1)	score (float, tenge); also P array (orders, states, states) = (11, 11, 11) and R array (states, orders) = (11, 11), plus a legality mask (11, 11)
B	shop, γ, number of episodes (int ≥ 2), seed	best level S (int), its policy, score, days used
C	P, R, mask, γ	V (11,), optimal policy, optimum score, number of sweeps and backups; 0 days
D	shop (only to simulate), γ, number of days (int), seed, α, half-life, ε	Q (11, 11), greedy policy, score, days and backups
E	results of B, C, D	table: score mean/sd/min/max, regret, env steps, backups, sec/run
F	fee K (int > 0), budgets (1,000 … 100,000 days)	regret tables per fee and per budget
G	tables from E and F	text

Data flow. (1) A builds the shop and gives P, R and the scorer. (2) C reads P, R and returns the optimum (the reference for regret). (3) B and D each use A's simulator and return a policy. (4) A scores each policy. (5) E subtracts each score from C's optimum → regret. (6) F changes K and repeats 2–5. (7) G reads the E and F tables.

Implementable alone? Yes: each part is specified by its input and output above. Bad inputs / unusable results: C stops at a tolerance and reports the number of sweeps (if it did not converge the optimum is not trusted and regret would be wrong, so this has to be reported); D must never choose an order that does not fit (the mask) and the last day of a 100-day episode must still bootstrap (truncation, not termination); B returns the best of the levels it tried even if all are poor. Any route's policy that orders more than fits is illegal and is rejected by the scorer/mask. If γ ≥ 1 the endless-shop score does not exist, so the harness rejects it (Q-learning's driver raises an error).

3. Constraints, assumptions and the reason for the split

Constraints. B and D may use only the simulator (days), never P or R. C may use P and R, never days. All three are scored by the same score_policy, with the same γ, shop and (for B and D) the same ten seeds. Orders must fit the shelf capacity (10). D's step size and ε are fixed in advance, not tuned per shop.

Assumptions.

The demand distribution does not change over time (matters for C, D and for the exact score).
The shop has no end state: the 100-day episode is only a calendar cut (matters for D).
Value iteration's policy is optimal under the scoring rule, so it can be the reference for regret (matters for E, F).
P and R are known exactly to C (this is the assumption of C; it is false for a real manager).
Ten seeds are enough to see the spread (matters for E, F, G).

Why this split. The split follows what each route is allowed to know, since that is what the lab compares and what the recommendation depends on. The scoring and the optimum are separate from the routes, so that no route can grade itself.

Rejected alternative. Splitting by code stage (build environment → train → evaluate → plot) with the three routes inside "train". I rejected it because the three routes would not be separate subproblems, and the differences in inputs (model vs days vs simulator) would be hidden inside one block; then the question "what does each route need?" could not be answered by looking at the decomposition.

Most harmful assumption if wrong. That the optimum from value iteration is correct (the model is exactly right and iteration converged). If it were wrong, every regret would be measured against the wrong reference and all rankings would shift.
