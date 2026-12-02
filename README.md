# Backtracking Template: A Python Framework That Handles Subsets, Permutations, and N-Queens (With Pruning Numbers and When to Use DP Instead)

If you searched for "backtracking template," you want one reusable skeleton you can adapt to most backtracking problems instead of re-deriving the recursion every time. Here it is: four small functions plus a `choose → explore → unchoose` loop. Below you'll get the skeleton, the per-problem variants (subsets, combinations, permutations with duplicates, N-Queens), real numbers on how much pruning saves, the three mistakes that break most implementations, and a short guide on when backtracking is the wrong tool entirely.

> **Quick take:** the template below is free and enough for most readers. If you also want a systematic way to recognize *which* pattern a new problem needs, AlgoMonster sells that as a course built around roughly 48 reusable code templates and a decision flowchart: Pro is **$99/year or $189 lifetime** on its pricing page, with a free plan to try first. 👉 [See AlgoMonster's current plans and prices](https://algo.monster/special-offer?fpr=li69)

## AlgoMonster pricing at a glance

AlgoMonster (algo.monster) sells a pattern-based coding interview course: text lessons, reusable code templates, a pattern-recognition flowchart, speedrun drills, and an AI assistant. Its pricing page currently lists three tiers:

| Plan | What you get | Price | Billing | Link |
| --- | --- | --- | --- | --- |
| Free | The pattern flowchart and limited lessons; templates, company question banks, and most content stay locked | $0 | — | [Start with the free plan](https://algo.monster/subscribe?fpr=li69) |
| Pro – Yearly | Full Pro content: Foundation course, ~48-template library, 300 curated problems, Speedrun drills, AI coding interview practice, low-level design, LLM and agentic workflow courses, Discord community | $99 (shown 50% off) | Per year | [Check Pro Yearly pricing](https://algo.monster/special-offer?fpr=li69) |
| Pro – Lifetime | Same content as Pro Yearly, plus free updates to that content | $189 (shown 50% off) | One-time | [Check Pro Lifetime pricing](https://algo.monster/special-offer?fpr=li69) |

Two details worth knowing before any of that matters: specialized partner courses (such as Quant SWE Interview Prep) are sold separately, and there is no monthly plan. The billing fine print gets its own section further down, near the point where you'd actually decide.

## The four-function backtracking template

Backtracking is depth-first search over a decision tree. At each node you pick a choice, add it to your partial solution, recurse, then undo it and try the next choice. Nearly every backtracking problem fits this skeleton:

python
def is_valid_state(state):
    # True when `state` is a complete, valid solution
    return check(state)

def get_candidates(state):
    # Next moves that don't immediately violate a constraint
    return []

def backtrack(state, solutions):
    if is_valid_state(state):
        solutions.append(state.copy())  # copy, never a reference
        # Add `return` here only if you need ONE solution;
        # leave it out to enumerate every solution
    for candidate in get_candidates(state):
        state.append(candidate)      # choose
        backtrack(state, solutions)  # explore
        state.pop()                  # unchoose

def solve():
    solutions = []
    backtrack([], solutions)
    return solutions


Three things in this skeleton carry most of the weight:

- **`solutions.append(state.copy())`** copies the state. If you append the reference, every "solution" in your list mutates into the last one you found, and you'll debug it for an hour.
- **The unchoose step (`state.pop()`)** hands the exact same state object to every branch. You mutate it going down, recurse, then restore it on the way out. Skip the unchoose and every branch inherits the previous branch's leftovers.
- **The commented `return`** decides what the function is for. Enumerating all N-Queens boards means visiting every valid leaf. Looking for any single valid solution means returning on the first hit. Same skeleton, one line of difference.

For most problems, `get_candidates` is where the real work happens. It's the function that encodes the problem's constraints, and it's also where pruning lives. Everything else stays nearly identical from problem to problem.

## Adapting the backtracking template to each problem type

### Subsets

For `[1, 2, 3]`, every partial state is already a valid answer, so you record the state at **every** recursion level, not just at leaves. Pass a `start` index so you only ever consider elements after the current one. That single parameter prevents `[1,2]` and `[2,1]` from both appearing as "different" subsets, and it guarantees each of the 2^n subsets is generated exactly once.

If the input has duplicates (say `[1, 2, 2]`), sort it first, then skip a candidate when `i > start and nums[i] == nums[i-1]`. The sort makes duplicates adjacent; the condition keeps the *first* occurrence at each level while skipping its later twins. For `[1, 2, 2]` this yields exactly six subsets: `[[], [1], [1,2], [1,2,2], [2], [2,2]]`.

### Combinations

Same start-index logic, plus a base case at `len(path) == k`. Recurse with `backtrack(i + 1)` so no element is reused. One prune worth adding for larger inputs: before recursing, check whether enough numbers remain to fill the path. If `(n - i + 1) < (k - len(path))`, break out of the loop. For n=4, k=2 you're enumerating C(4,2) = 6 combinations either way, but that check keeps the dead branches out of the tree as n grows.

### Combination Sum (and its variants)

When elements may be reused unlimited times (Combination Sum I), recurse with `i` instead of `i + 1`. When each element may be used once and the input contains duplicates (Combination Sum II), advance the index *and* skip duplicates at the same recursion level. Combination Sum III combines both prunes: return early when `current_sum > n`, and break when `(9 - i + 1) < (k - len(path))`.

### Permutations

Order matters here, so a start index no longer works. Track what's currently in the path with a `visited` array (or set) and consider every unused element at each step.

The duplicates case has one genuinely subtle condition:

python
if visited[i] or (i > 0 and nums[i] == nums[i-1] and not visited[i-1]):
    continue


The second clause skips a duplicate **only when the previous identical element hasn't been used in the current path**. If `visited[i-1]` is True, the previous duplicate is already inside the path, and using the current one is legitimate (it lands in a different position). If it's False, you're at the same decision level picking the same value twice, which produces a duplicate permutation. For `permuteUnique([1, 1, 2])` this gives exactly three results: `[[1,1,2], [1,2,1], [2,1,1]]`.

### N-Queens

The classic constraint-satisfaction application. Track three sets as you place queens: occupied columns, occupied diagonals, and occupied anti-diagonals. A "downward" diagonal has a constant value of `row - col`; an anti-diagonal has constant `row + col`. Checking a placement against three sets is O(1), and after each recursive call you remove the queen from all three. This is also a clean example of the template's shape: `is_valid_state` becomes `len(state) == n`, and `get_candidates` discards every column that would put the next queen under attack.

## How much pruning actually saves

The theoretical complexity of backtracking is exponential. The practical cost is often orders of magnitude lower, and the gap is worth seeing in numbers:

| Problem | Full search space | After pruning (typical) |
| --- | --- | --- |
| Subsets, n=20 | 2^20 ≈ 1M | ~1M (no constraints to prune) |
| Permutations, n=8 | 8^8 ≈ 16M | 40,320 (the `visited` check eliminates most) |
| N-Queens, n=8 | 8^8 ≈ 16M | ~15,720 positions visited |
| Combination Sum (sorted + break) | varies | often 10–100× smaller |

The N-Queens figure is the striking one: pruning at each row kills invalid columns and diagonals immediately, so the tree you actually walk is about three orders of magnitude smaller than brute force.

Translate those numbers into input-size limits and you get usable rules of thumb:

- **Subset-style problems (2^n):** n ≤ 20 is usually fine; n ≤ 25 needs heavy pruning; n > 30 is a red flag.
- **Permutation-style problems (n!):** n ≤ 10 is fine; n = 12 means roughly 500 million states, which is probably too slow.

One more principle that separates fast solutions from correct-but-slow ones: **write the constraint check before you recurse, not after.** Checking in the base case is technically correct, but you'll walk the full depth of every doomed branch before discovering it was invalid.

On space, the answer interviewers actually want is simple: auxiliary space is O(n). The recursion stack holds one frame per tree level, and the current list, `used` array, and constraint sets are all O(n). What dominates in practice is the output itself: storing every subset costs O(2^n × n), every permutation O(n! × n). No clever algorithm reduces the cost of what you're required to emit.

## When backtracking is the wrong tool

The cleanest boundary in interview prep: **memoize when you need a number per state; backtrack when you need the paths.** If all you want from a subproblem is a count or an optimum, caching collapses the exponential tree. If the deliverable is every solution path, the output is exponentially large and no cache can shrink work you must produce.

Concrete pair that shows the divide: Word Break uses DP to answer *can* the string be segmented, in O(n²). Word Break II asks for *all* segmentations, which is a natural backtracking job. Same input, different deliverable, different technique. A question like "how many ways can you make change for $N?" is a counting problem; enumerating and counting via backtracking will be exponentially slower than the DP formulation.

## Three pitfalls that break backtracking implementations

1. **Passing copies instead of restoring state.** Writing `backtrack(current + [choice], ...)` avoids the unchoose step and is fine for small inputs. It costs O(n) per call for the copy, and at n levels deep that multiplies your total work by O(n). For larger inputs, mutate in place and restore explicitly.
2. **Forgetting to sort when duplicates exist.** The skip condition `i > start and candidates[i] == candidates[i-1]` only works on sorted input. Unsorted, you'll generate the same subset through different paths.
3. **Using backtracking where DP belongs.** Covered above, but it's the most common conceptual error: enumerating to count is the slow route whenever a recurrence exists.

A Python-specific trap: the default recursion limit is about 1,000 frames. A deep board or a DFS over a few thousand elements raises `RecursionError` long before it runs out of time. `sys.setrecursionlimit` buys headroom; converting to an explicit stack removes the ceiling entirely.

## Should you learn patterns through a course?

The template above generalizes, but it doesn't tell you which pattern a brand-new problem needs, and that recognition step is what most people actually fail in interviews. This is where a structured course earns its price, and AlgoMonster is one of the more credible options in this niche. Its pitch is that across thousands of interview questions, the same small set of shapes keeps repeating: two pointers, sliding window, specific kinds of search. You get a flowchart to map a new problem to its pattern, roughly 48 templates to write the code, 300 curated problems that teach the patterns (rather than 3,000 random ones), and Speedrun drills to verify a pattern stuck. Users on Reddit describe using it as a "textbook" alongside LeetCode practice, and several specifically credit its templates for recursion, DFS, and memoization; one reviewer on the site's own pages, a senior SDE at Amazon, says the course changed how he modeled interview problems entirely. 👉 [Browse AlgoMonster's full plan list](https://algo.monster/subscribe?fpr=li69)

### Before you pay: the billing fine print

These are the details that don't make it into the marketing, gathered from the terms page and user reports:

- **No monthly plan.** Full access means committing to at least a year up front.
- **The 50% discount has no stated end date.** Both paid plans carry "limited-time offer" wording, but the page gives no expiration.
- **Prices have moved before.** AlgoMonster's own comparison blog listed the yearly plan at $119 while the pricing page showed $99; a March 2026 third-party breakdown pegged Yearly anywhere from $119 to $299 and Lifetime at $459; a mid-2024 Reddit thread caught a sale dropping the yearly price from $297 to $89. Treat the price on the page as that day's price.
- **Refund terms are thin.** The Terms and Conditions page had no refund, cancellation, or renewal section when last checked in October 2026; the pricing page says only "Cancel or upgrade anytime." On AlgoMonster's own forum, users reported yearly renewals they didn't expect, and one said cancelling stopped only the next billing period without refunding the charge already taken. Other users did get refunds by emailing support, with mixed reports on response speed. If you buy Pro Yearly, set a calendar reminder before the renewal date.

## FAQ

**Is backtracking just DFS?** Backtracking is DFS over a decision tree with an undo step. Plain graph DFS marks nodes visited and never unmarks them; backtracking removes a choice after each recursive call so sibling branches start from a clean state.

**What input size can backtracking handle?** As the numbers above show: subsets up to n ≈ 20, permutations up to n ≈ 10, and constraint problems like N-Queens further with good pruning. Larger inputs asking for a count or an optimum usually want DP.

**Should I memorize the template or understand it?** Understand the choose/explore/unchoose rhythm and the role of each of the four functions. The template is a checklist that keeps you from forgetting the copy, the unchoose, or the duplicate handling, and those are exactly the bugs that eat interview time.

**Does the free plan include the flowchart?** Yes. The flowchart is free; the templates section, company-specific question banks, and most lessons require a paid plan.

## The short version

- You only need this backtracking template for an interview next week: use it, practice on free problem banks, spend nothing.
- You keep fumbling the "which pattern is this?" step and want systematic training: start with the free flowchart, and if it clicks, Pro Yearly at $99 covers a full prep cycle.
- You're prepping over more than a year or simply dislike auto-renewals: Pro Lifetime at $189 is a one-time payment with free content updates, and it's the plan least exposed to the renewal complaints above.

Whichever route you take, confirm the current price on the page before checking out, and if you go yearly, put that renewal reminder in your calendar now. 👉 [Open AlgoMonster's plan page](https://algo.monster/special-offer?fpr=li69)
