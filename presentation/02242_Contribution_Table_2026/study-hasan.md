# Study guide: Hasan (s262722)

## Your rows (16 points, cap 10)
| Row | Pts | What you claim |
|---|---|---|
| NCR | 6 | The **guide**: the interval analysis that marks sites as uncertain or settled, and the `guided` strategy |
| PWP | 3 | Paper writing |
| PEX | 2 | Illustrating examples (`f(x)`, `assertDerivedRange`, `neverAsserts`) |
| PDI | 3 | The pipeline figure (Fig. 1) |
| PMG | 2 | Project management |

Read first: paper §2.3 (the analyzers), §3 (the worked example), §4.2 (sites), §4.4 (selection), §6.3 (RQ1), §6.6 (why it failed).
Code: `solutions/static/src/abstractions.py` (`SignSet`, `Interval`), `solutions/static/src/static.py` (the abstract interpreter),
`solutions/static/src/export.py` (exports the guide's state per instruction), `solutions/metamorphic/src/selection.py` (strategies).

## Concepts you must be able to explain

**Abstract interpretation.** Run the program on *abstract values* (sets of possible values) instead of concrete ones,
until a fixpoint is reached. The result over-approximates every real execution.

**Sign domain.** An abstract value is a subset of {−, 0, +}.
- α(V) = {sign(v) | v ∈ V}.
- γ(S) = {v | sign(v) ∈ S}.
- 0 is exact ({0}), but 1 is just {+} and −1 is just {−}. **This is the key fact behind the result.**

**Interval domain.** An abstract value is [l, h] over 32-bit integers. α(V) = [min V, max V]. It keeps exact
constants: 1 is [1, 1].

**Neither domain is more precise in general.**
- An interval has no holes: `x != 0` leaves [−∞, ∞], while sign-narrow gets {−, +} and proves `1/x` safe.
- Intervals prove `n > 100 && n < 50` infeasible; signs cannot.
- Numbers: sign-narrow is strictly better on 11 methods, interval on 3.

**Refinement at branches.** At `if (x > 0)`, intersect x with the values that make the condition true (on one edge) or false (on the other).
- `static-sign` never refines.
- `static-sign-narrow` and `static-interval` refine.
- Only local variables are refined, not expressions such as `x+1`.

**Widening.** Applied at loop heads, on the back edge. A bound that keeps growing jumps to ±∞, so the analysis terminates.
For signs, widening is just the join, because the lattice is finite.

**The three analyzers under test** share one implementation: `static-sign`, `static-sign-narrow` and `static-interval`.

**The guide** is `static-interval`, run once on the original method. From its state before each instruction:
- a branch is **uncertain** if its condition can be both true and false;
- a division is uncertain if the divisor may be 0 and may be nonzero;
- an array access is always uncertain.

A site on a line with an uncertain instruction is **uncertain**. A site on a line with a branch that has a state but no uncertain
instruction is **settled**. The guide has no state only where it gives up (the 19 sites in `BitOperations`).
- Numbers: **408 sites = 368 uncertain (90%) + 21 settled + 19 no state.**
- A *candidate* is an uncertain site.

**Strategies** (§4.4). All of them order the same 408 sites; the first N are rewritten.
- `random`: a uniform shuffle.
- `syntax`: closest to `/`, `%` or `assert` first.
- `guided`: candidates first, in random order, then the rest.
- `guided-strict`: candidates only in methods with an uncertain divisor or an array access (215 sites). Defined after counting candidates.
- `settled`: settled sites first. **Exploratory**, defined after seeing the results.
- Budget: 50% gives N = 204, 25% gives N = 102. 10 seeds.

**Result (RQ1, 50% budget).**
- Pool: rewriting all 408 sites gives only **5 distinct inconsistencies**, all from R2-strict.
- Means per run: random **3.1**, syntax **3.6**, guided **0.3**, guided-strict 0.0, settled 5.0.
- Guided vs. random: **p = 0.002, Â12 = 0.10**.
- The answer is the same in all four settings (two budgets, with and without Guards).

**Why it failed (§6.6).** `Loops.neverAsserts`: `i = 1; while (i > 0) {}; assert false;`.
- Sign: i ∈ {+}. `{+} > {0}` is always true, so the loop never exits and the prediction is {*}.
- After R2-strict, `i >= 1` is `{+} >= {+}`, which is unknown, so the prediction becomes {AE, *}.
- The interval guide knows i ∈ [1, 1] and decides both forms, so the site is **settled**. Guided spends its budget
  on the 368 uncertain sites (N = 204 < 368) and never reaches it.
- **4 of the 5** inconsistencies arise only at settled sites.
- Only 1 of the 368 uncertain sites gives an inconsistency (Guards:138).

**Lesson.** A guide should model the abstraction of the *analyzer under test*: here it should ask "is this decided
by signs?", not "is this decided by intervals?". Future work: score uncertainty in several domains, or a reduced
product of signs and intervals.

**Cost (RQ2).** The guide takes 0.3 s of 234.6 s in total; validation takes 232.5 s.

## Your PEX/PDI rows
- `f(x)` (§1): two equivalent methods; an imprecise analyzer may warn about division by zero in only one of them.
- `assertDerivedRange` (§3):
  - line 138: x ∈ [−∞, ∞], so the site is uncertain;
  - line 139: y ∈ [1, ∞], so the site is settled;
  - sign-narrow proves the assert in the original;
  - `x >= 0 → x > -1` and `y > 0 → y >= 1` both change {ok} to {ok, AE};
  - both variants count as one distinct inconsistency (same analyzer, method, rule and change).
- Fig. 1: Java source → guide → site finder → selection → rewrite one site → validation → analyzer → compare outcome sets.

## Likely questions
1. *Why intervals as the guide?* They keep exact constants and bounds, so they decide the most branches. That is exactly
   why the guide settles sites where the sign analyzers are still unsure.
2. *Why is the result negative?* The guide and the analyzers disagree about what is "decided". See neverAsserts above.
3. *Is it unsound to report AE in the variant?* No. It is imprecise. The assert is unreachable, so {AE, *} over-approximates.
4. *Why doesn't static-interval show any inconsistency?* It represents 0, 1 and −1 exactly, so `x > 0` and `x >= 1`
   refine to the same interval.
5. *Why isn't settled-first your result?* It was defined after seeing the pool, and it finds all 5 by construction,
   because 21 < N. It's a hypothesis for future work, not evidence.
6. *What does widening do to the sign domain?* Nothing beyond the join; the lattice is finite (height 3).
7. *Galois connection?* α and γ form one: α(V) ⊑ S ⟺ V ⊆ γ(S). The code has checks for poset, lattice and Galois properties in `abstractions.py`.
