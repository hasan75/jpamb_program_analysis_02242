# Study guide: Abdullah (s260128)

## Your rows (16 points, cap 10)
| Row | Pts | What you claim |
|---|---|---|
| ISY | 5 | The **site finder**: a tree-sitter analysis of the Java source that finds where a rule may be applied |
| NCR | 4 | The **rewrite rules** R1-invert, R2-swap, R2-strict, R2-split: applying them and why they preserve semantics |
| EST | 2 | Statistics (shared with Aunoy) |
| PWP | 2 | Paper writing |
| PRW | 3 | Related work on testing analyzers against a reference: Klinger 2019, Cuoq 2012, Taneja 2020 |

Read first: paper §4.1 (inconsistency), §4.2 (sites), §4.3 (rewrite rules + Table 2), §5 (implementation), §7 (threats).
Code: `solutions/metamorphic/src/sites.py` (find sites, apply a rewrite), `rules.py` (the four rules and the
precondition check), `javaexpr.py` (Java expression helpers).

## Concepts you must be able to explain

**Site.** A pair of (syntax node, rule) where the rule's precondition holds. One `if (x > 0)` can give three sites:
R1 on the `if`, R2-swap and R2-strict on the comparison. All 408 sites in 100 methods are *eligible*.
By rule: R1-invert 82, R2-swap 178, R2-strict 87, R2-split 61.

**How the site finder works (§5).**
- It parses the source with **tree-sitter** and resolves each name by scope (is `x` a local `int`?).
- It skips methods it cannot parse completely.
- A variant replaces the byte range of **one syntax node**, so each variant contains exactly one rewrite.
- Source lines are later joined with the guide's per-line uncertain/settled flags.

**Shared precondition.** Every operand must be a *pure* `int` expression:
- allowed: int literals, int locals and parameters, arithmetic and bitwise operators, `a.length` of a local array, `a[i]` of a local `int[]`;
- not allowed: method calls, `++`, assignments, casts, fields, other types.

So evaluating an operand has no side effects, and evaluating it twice gives the same value. **No rule adds or removes arithmetic**,
because that could overflow: `x+1 > y` and `x >= y` differ at `Integer.MAX_VALUE`.

**The four rules (Table 2).**
| Rule | Example | Why it is equivalent |
|---|---|---|
| R1-invert | `if (c) A else B` → `if (!c) {B} else {A}` | The negation is pushed down by De Morgan (`x > 0` → `x <= 0`). Same operands, same order, same short-circuiting, so it throws when the original throws and otherwise takes the same branch. A missing `else` becomes `{}`, and braces keep `else if` chains correct. |
| R2-swap | `a < b` → `b > a` | Same truth value. But b is now evaluated first, so at most one operand may throw. |
| R2-strict | `x > 5` → `x >= 6`, `x <= 5` → `x < 6` | x > c ⟺ x ≥ c+1. c must be a decimal literal, and c±1 must fit in 32 bits. The computed literal is written, never `c+1`. |
| R2-split | `a != b` → `(a < b \|\| a > b)`, `a == b` → `(a <= b && a >= b)` | Trichotomy. a and b may be evaluated twice, which is safe because they are pure. |

**Inconsistency (§4.1).** For one analyzer A, A(m) ≠ A(m′), where m′ is a valid variant of m. Inconsistencies are counted as *distinct*
tuples (A, m, rule, A(m), A(m′)): the same method, rule and change count once.

**Result to know.**
- All 5 distinct inconsistencies come from **R2-strict**, at sites where the literal changes to or from 0. There are 42 such sites.
- R1, R2-swap and R2-split change no outcome set, because both domains refine both operands alike on either edge.

## Your EST share
- Two-sided **Mann–Whitney U** test: does one strategy's per-run count tend to be larger than another's? It is non-parametric and makes no normality assumption.
- **Â12** (Vargha–Delaney): the probability that a run of strategy A finds more than a run of strategy B, with ties counted half. 0.5 means no difference.
- Guided vs. random at 50%: p = 0.002, Â12 = 0.10.

## Your PRW papers (§8)
- **Klinger et al. 2019**: insert synthesized assertions into correct C programs, and flag the analyzers that disagree with the majority.
- **Cuoq et al. 2012**: test Frama-C on random Csmith programs against compiled execution.
- **Taneja et al. 2020**: compare LLVM's dataflow analyses with maximally precise results from an SMT solver.
- **How we differ:** all three need a *reference*. Our oracle is the same analyzer on an equivalent method.

## Likely questions
1. *Why not rewrite `x+1 > y` to `x >= y`?* Overflow: at x = MAX_VALUE, x+1 wraps to MIN_VALUE.
2. *Why must at most one operand throw for R2-swap?* If both may throw, swapping changes which exception happens first.
3. *Why tree-sitter on the source, not bytecode?* The rules are source rewrites. The variant is recompiled and the analyzers read the new bytecode.
4. *Why do only R2-strict rewrites cause inconsistencies?* The sign domain is exact for 0 but not for 1 or −1. `x > 0` vs. `x >= 1` is decided differently.
5. *How do you know a rewrite is correct?* By an equivalence argument per rule (above), plus testing every variant (Afonso and Aunoy's part, §4.5, §6.5).
