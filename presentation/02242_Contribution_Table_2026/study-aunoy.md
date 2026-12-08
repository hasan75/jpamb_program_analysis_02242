# Study guide: Aunoy (s260125)

## Your rows (16 points, cap 10)
| Row | Pts | What you claim |
|---|---|---|
| ISY | 5 | The **`syntax` strategy**: a syntactic analysis that orders sites by distance to `/`, `%` or `assert` |
| NTS | 3 | The **wrong-rewrite (mutant) check**: does validation catch rewrites that do change behavior? |
| EST | 3 | **Statistics**: Mann–Whitney U, Â12, Bonferroni |
| PWP | 3 | Paper writing |
| PRW | 1 | Chen et al. 2018, the metamorphic testing survey |
| PMG | 1 | Project management |

Read first: paper §4.4 (selection), §6.2 (setup), §6.3 (RQ1 + Table 3), §6.5 (RQ3), §7 (threats).
Code: `solutions/metamorphic/src/selection.py` (`syntax_distance`, `anchor_lines`, `order`),
`solutions/metamorphic/src/validate.py` (the `mutant`/`mutants` functions, run with `--mutants`), `experiments/stats.py` (`a12`, `test`).

## Concepts you must be able to explain

**The `syntax` strategy (ISY).** It uses no analysis, only the syntax tree.
- For each site, compute the distance in source lines to the nearest `/`, `%` or `assert` in the same method.
- Order sites closest first. Sites in methods without any of these come last. Ties are shuffled with a seeded RNG.

The idea: rewrites near a division or an assert are more likely to change a divide-by-zero or assertion-error prediction.
It is the **baseline that uses syntax but no abstract state**, so it shows whether the guide adds anything beyond syntax.
- Result at 50%: syntax **3.6** per run, random 3.1, guided 0.3. Syntax was best.
- Guided vs. syntax: p < 0.001.

**Shared budget and seeds.** Every strategy orders the same 408 sites, and the first N are rewritten.
- 50% gives N = 204; 25% gives N = 102.
- 10 seeds per strategy. Each (strategy, seed) gives one reproducible order.

**The mutant check (NTS).** To show the test inputs *can* expose a wrong rewrite, we made deliberately wrong rewrites:
- R2: off-by-one, or the opposite operator;
- R1: negating the condition without swapping the branches.

Numbers: **260 mutants. 31 are equivalent on all inputs** (each has a written argument). The inputs reject **227 of the other 229**.
The **2 survivors** (in `Dependent`) need coordinated values in several parameters; the synthesis varies one parameter at a time.

**Statistics (EST).**
- Unit: one *run* = one strategy, budget and seed. The measure is distinct inconsistencies per run, summed over the 3 analyzers.
  It is summed because the per-analyzer counts are tiny, and static-interval has none.
- **Mann–Whitney U** (two-sided): a rank test; is one sample stochastically larger? It needs no normality, which suits small counts with many ties.
- **Vargha–Delaney Â12**: P(a run of A finds more than a run of B) + ½·P(tie). 0.5 means no effect; 0.10 means guided is almost always worse.
- **Bonferroni:** 16 planned tests (two guided strategies × two baselines × four settings: two budgets, with and without Guards).
  2 can't be computed because all strategies find 0 (identical samples). For the 14 that can, the threshold is 0.05/14 = **0.0036**.
  Every one has p ≤ 0.002.
- Key line: guided vs. random at 50% gives **p = 0.002, Â12 = 0.10**.
- Caveat (§7): the p-values describe these seeded orders over a fixed pool of 5, not programs in general.

## Your PRW paper
- **Chen et al. 2018**, *Metamorphic Testing: A Review of Challenges and Opportunities*. Metamorphic testing replaces a missing oracle
  with a *relation* between the outputs of related inputs. Our relation: equivalent methods should get the same outcome set.

## Likely questions
1. *Why is syntax better than random?* The inconsistent sites are close to an assert or a division. `Loops.neverAsserts` has
   `assert false` and `Loops.neverDivides` has `0 / 0` on the line right after `while (i > 0) {}`, so syntax ranks these sites early.
2. *Why is a mutant "equivalent"?* A wrong-looking rewrite can't change behavior when the value that would tell the two versions apart never occurs there.
   Real examples from `project/step6/equivalent-mutants.json`: "the loop body never runs in either version", and "constant array data, no element is 0".
   Each of the 31 has a written argument.
3. *Why not a t-test?* The counts are small integers with many ties and are not normal.
4. *Why Bonferroni?* There are many tests, so the chance of one false positive must be controlled.
5. *What's wrong with the `settled` strategy's p-value?* It was defined after seeing the data, so it's exploratory and not evidence.
