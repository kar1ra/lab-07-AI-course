# JUSTIFICATION — which route, and why
All numbers below are printed by my notebook (lab07_three_routes.ipynb) and are in results.json. Scoring rule: exact expected discounted return, endless shop, γ = 0.95, start stock 5. Seeds: the same ten (0–9) for every route that uses randomness. Regret = optimum − score, in tenge.

1. What was held identical

I wrote three functions: bellman_backup (value iteration), epsilon_greedy and q_update (Q-learning). The shop, the drivers, score_policy, compare_strategies and the checks were supplied and not edited. check_bellman_backup and check_q_learning both pass (printed in Part 2a/2b and again in Part 5). The checks test the backup against the expected reward, against a constant V, and against the demand distribution from day_outcome; and the choice/update against small cases. They do not test that Q-learning converges or that the policy is good: that is only visible in the tables.

Identical for all routes: the shop (ShopParams() with fee 0 in Part 3; fee K = 200 in Part 4b/4c), γ = 0.95, the score (score_policy), and seeds 0–9 (see GAMMA, SEEDS, SHOP in Part 1 and the arguments of compare_strategies). Not identical: the days each route used. Sweep: 33,000 days (30 episodes × 11 levels × 100 days); Q-learning: 100,000 days; value iteration: 0 days (it reads the table). In Part 4c the sweep and Q-learning get the same budgets. The Q-learning settings were the defaults, unchanged: α = 0.5, half-life 50 (step α/(1+n/50)), ε = 0.2.

2. Why each route behaves as it does

Order-up-to sweep. Principle: it searches only inside one family of policies ("top up to S"). So its answer can be no better than the best member of that family, however many days it uses. Lecture shop (K = 0): the best member (S = 4) is optimal, so regret is 0.0 (8,460.2 tenge, same as value iteration). With a fee of 200 the best level is still 4 but scores 5,082.2 against the optimum 6,065.5: regret 983.3, and it stays 983.3 at 30,000 and 100,000 days. This confirms the expectation: more days do not help, because the error is in the family, not in noise. Optimal behaviour with a fee is "order up to 6 only when stock ≤ 2": it waits and orders in bigger batches, which the order-up-to rule cannot do (it pays the fee every time stock is below S). It stops applying whenever the best policy is outside the family.

Value iteration. Principle: the Bellman optimality backup is a contraction for γ < 1, so repeating it converges to the unique optimal V, and the greedy policy is optimal. Run: it converged in 386 sweeps (25,476 backups) at K = 0 and 24,882 backups at K = 200, with 0 days and about 0.01 s per run, and no spread across seeds (it has none: it is deterministic). It stops applying when there is no table P, R (a real shop where demand is unknown), when the model is wrong (then it is exactly optimal for the wrong shop), or when the state space is too large to hold the table.

Q-learning. Principle: the sampled update is an estimate of the Bellman optimality backup; with every (state, order) pair tried often enough and a decaying step size it converges to the optimal Q without a model. I expected it to approach the optimum but with run-to-run noise. Run: at K = 0 mean regret 39.2 (sd of score 41.5, min 8,341.5, max 8,460.2); at K = 200 mean regret 86.2 (sd 108.2, min score 5,691.6, max 6,044.3). It was never exactly equal to the optimum on average, which matches the noise expectation. It stops applying when exploring costs real money (ε = 0.2 means one day in five is a random order), when exploration does not cover the states, or with a constant step size (README: regret grew with days in the instructor's runs; I did not run that myself).

3. What was measured

Conditions: shop with fee 0 (Part 3) and fee 200 (Part 4b); γ = 0.95; ten seeds; Q-learning 100,000 days, α = 0.5, half-life 50, ε = 0.2; sweep 30 episodes per level (33,000 days). Anyone can reproduce this by running the notebook top to bottom (seeds are fixed).

Shop	Route	Score mean	sd	min	max	Regret mean	Days	Backups
K = 0	sweep	8,460.2	0.0	8,460.2	8,460.2	0.0	33,000	0
K = 0	value iteration	8,460.2	–	–	–	0.0	0	25,476
K = 0	Q-learning	8,421.0	41.5	8,341.5	8,460.2	39.2	100,000	100,000
K = 200	sweep	5,082.2	0.0	5,082.2	5,082.2	983.3	33,000	0
K = 200	value iteration	6,065.5	–	–	–	0.0	0	24,882
K = 200	Q-learning	5,979.3	108.2	5,691.6	6,044.3	86.2	100,000	100,000

Equal days (K = 200, ten seeds), regret mean (sd; max for Q-learning):

Days	Q-learning	Sweep (days used)
1,000	641.8 (355.3; max 1,424.8)	1,004.2 (2,200)
3,000	351.4 (221.3; max 747.6)	1,004.2 (2,200)
10,000	204.6 (203.2; max 687.3)	1,004.2 (9,900)
30,000	46.2 (40.5; max 135.5)	983.3 (29,700)
100,000	86.2 (108.2; max 373.9)	983.3 (99,000)

Why K = 200. The table in 4a shows regret of the best order-up-to rule of 0.0 (K = 0), 54.3 (K = 50), 352.1 (K = 100), 983.3 (K = 200), 1,896.2 (K = 300), 2,864.5 (K = 400). I chose 200 because the sweep loses clearly there (about 16 % of the optimum, against 5 % at K = 50), the optimal policy differs in structure from order-up-to (order only when stock ≤ 2), and the shop is still not extreme (the fee equals one unit's margin of 200 tenge, and the regret is smaller than at 300 or 400). It is also the fee at which the README gives the instructor's reference measurements.

Why regret, same seeds. With a fee the scores can be negative or large, and a percentage would not mean much; regret measures distance from the same reference in tenge. Same seeds so that a difference between routes is not a difference in luck of the demand stream.

4. The choice, and what would reverse it

Recommendation. For a manager who knows the transition table and rewards (demand distribution, prices, fee): value iteration. It gives the exact optimum (regret 0.0 at both K = 0 and K = 200), uses 0 days of experience and about 0.01 s. Against the sweep it wins by 983.3 tenge at K = 200 (about 16 % of the optimum 6,065.5), and against Q-learning by 86.2 on average (and by 39.2 at K = 0), with no seed-to-seed risk.

For a manager who has no model and can only learn from days: Q-learning, because it does not need P and R, and at K = 200 its mean regret (46.2 at 30,000 days) was far below the sweep's 983.3. But a day costs a day: the sweep and Q-learning here use simulated days, and for a real shop even 1,000 days is almost three years. At 1,000 days Q-learning's mean regret is 641.8 against 1,004.2 for the sweep, but its worst seed (1,424.8) was worse than the sweep's worst (1,192.5), so with a very small budget I would not claim Q-learning is safer.

What would reverse it. Without the model, value iteration is not available. With fee 0 and a tiny budget the sweep is enough (regret 0.0 at K = 0: the best order-up-to rule is already optimal, and it is the cheapest to explain). If the number of states grew so that the table could not be held, value iteration would fail and a sampled method would be needed. If the real demand differs from the model, value iteration's answer is only as good as the model.

5. What this comparison cannot settle

One shop (capacity 10, one demand distribution), two fees (0 and 200 in the route comparison), ten seeds, and one setting of Q-learning (α = 0.5, half-life 50, ε = 0.2; I did not vary them). I did not measure the cost of Q-learning's random orders in a real shop. Differences smaller than the spread are not findings: Q-learning's mean regret at 30,000 days (46.2, sd 40.5) and at 100,000 days (86.2, sd 108.2) are within the spread of each other, so I cannot say that more days made it worse; and at 1,000–3,000 days the Q-learning and sweep spreads overlap (max 1,424.8 vs 1,192.5). Q-learning's ranking against the sweep is certain only at 10,000 days and above, where its means (204.6, 46.2, 86.2) are far below the sweep's 983.3–1,004.2. To make this more reliable I would run more seeds (say 50), several fees and demand distributions, and a few settings of α and ε. This tempers section 4: the recommendation of value iteration for a manager with a model is firm (it is exact), but "Q-learning beats the sweep for a manager without a model" is supported only on this shop and for budgets of about 10,000 days or more.

6. AI-use declaration

I used Cloud code for the explanation of the task, what i need to do and etc.
