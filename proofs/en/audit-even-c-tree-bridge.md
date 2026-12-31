VERDICT: Theorem A NOT REFUTED (0 errors, 0 gaps, 3 typos); computer-assisted proof, NO human expert review

# Independent adversarial audit of Theorem A

December 24, 2026 · DRAFT.

**Audited version.** Two pre-commitment early drafts of `proof-even-c-tree-bridge.md` (updated by its author during the audit) were examined. Sections **§1, §3, §4, and §5** of both drafts were read; the proof steps are identical. The updated draft adds Proposition 2.1 in §2, additional test lines in §4 and §5, and the revised form of Corollary 5.2. Section §2 (Proposition 2.1) is outside the requested scope; §6–§9 were read but not audited; any subsequent changes (including the December 25 committed snapshot and later addenda) are outside the scope of this audit.

## 1. Statement-by-statement verdict

| Statement | Verdict | Note |
|---|---|---|
| Lemma 1.1 (a)(b)(c) length formulas | CORRECT | by hand; also independent formula check: $6{,}810$ single, $9{,}288$ serial, $9{,}625$ crossed open cycles, all matching the formulas and vertex-simple |
| Rigidity conditions (S1)–(S3), $\tau = 0$ | CORRECT | "no witness" directly implies (S1)–(S3); the "$e$ rigid" assumption is not needed |
| Tree model ($|B| = c - 2$, $D_{ij} = d - 2 - (j - i)$, disjointness) | CORRECT | |
| Proposition 2.1 ($F_m$ family) | outside requested scope | hand sampling; scan for $m = 3 \dots 15$ finds single-ear rigidity only at $m = 4, 8, 12$ |
| Lemmas 3.1–3.5, 3.7 | CORRECT | by hand; $0$ violations in independent tree check written from definitions |
| Lemma 3.6 ($K \ge c/2 - 3$) | CORRECT | see (b) below |
| Lemma 4.1 (C0)–(C3) | CORRECT | by hand; also holds for any connected bridge |
| Proposition 4.2 ($4, 72, 16, 0$) | CORRECT | independent abstract scan written without reading the author's code: $4, 72, 16, 0, 0$ for $K = 1 \dots 5$ |
| Corollary 4.3 (Lemma K) | CORRECT | $0$ violations in the graph tests in §3 |
| Theorem A | CORRECT (computational part via independent code) | $c \le 24$ also verified by direct exhaustive enumeration |
| Theorem A remarks (1)–(3), Corollary 5.1 | CORRECT | remark (1) also checked by enumeration for odd $c = 5 \dots 23$ |
| Corollary 5.2 | CORRECT | $c = 10$: $32$, $c = 18$: $1{,}536$; no single-ear rigid trees at $c = 20, 22, 24$ (including $c = 20$) |

## 2. Targeted weak points

**(a) Definitions.** Since both leaves of a cherry have the same color in the tree, "different classes" and "odd label difference" are equivalent. "Odd cherry vertex" is independent of the choice of $e$ when $c$ is even ($|x - y|$ and $c - |x - y|$ have the same parity); it depends on $e$ when $c$ is odd, but Lemma K is only for even $C$. For $K \ge 2$, a cherry vertex has degree $1$ in $B$, hence is a leaf of every spanning tree.

**(b) $K \ge c/2 - 3$.** No choice of root or leaf ordering is used. In a class $X$, at most two endpoints and at most one leaf with a "large private branch" are excluded; every other leaf lies in a distinct mixed cherry (a cherry contains only one $X$-leaf, and for $c \ge 4$ cherries are disjoint). When $|X| \le 3$, the inequality holds trivially. Label density (consecutive labels) is not used.

**(c) Scope of the $K \le 3$ enumeration.** The conditions depend only on order type and the $\bmod 4$ residues of consecutive differences; every difference reduces to $1 \dots 4$. For $K = 4$, $4^7$ difference sequences $\times\; 105$ matchings $\times\; 2^4$ orientations cover all cases (the independent search prunes invalid partial configurations; since the conditions are hereditary, pruning is lossless). If there are more than four cherries, four are selected.

**(d) Combination.** $K \le 3$ and $K \ge c/2 - 3$ together force $c \le 12$, closing all even $c \ge 14$. Direct enumeration for the remaining $c = 4, 6, 8, 10, 12$ is genuinely necessary and was carried out; independent code produced the exact same results. No $c$ is left uncovered.

**(e) Vertex disjointness.** The $P$-segments $[0, i_1], [i_2, j_1], [j_2, L]$ used in a crossed pair are disjoint. In (C3), the third cherry vertex $p_m$ is a leaf of $T_B$, so it cannot lie on the $p_k$–$p_l$ path.

## 3. Independent computations (all independent auditor code)

| Audit run | Scope | Result |
|---|---|---|
| Abstract system search | abstract system, $K = 1 \dots 5$ | $4, 72, 16, 0, 0$ (matches author) |
| Exhaustive cubic tree enumeration, dense, $\tau = 0$ | ALL cubic trees for $c = 3 \dots 24$ ($254{,}371$ trees at $c = 24$), all labelings | single-ear rigid: $c = 3$: $6$, $c = 10$: $32$ (one tree), $c = 18$: $1{,}536$ (one tree), all others $0$; **two-ear rigid: $0$ for $c = 4 \dots 24$** ($c = 3$, i.e., $K_4$: $6$) |
| Exhaustive cubic tree enumeration, $\tau = 1, 3$ | $c = 5, 7, 9$ | $8$; $64 + 32$; $112$ (matches prior counts $8, 96, 112$) |
| Exhaustive cubic tree enumeration, sparse labels | author's $10$ $(c, N)$ pairs | $152, 160, 656, 3{,}408, 448, 8{,}320, 1{,}600, 49{,}928, 2{,}048, 1{,}120$: all ten match; two-ear rigid $120 + 56 + 424 + 128 = 728$ matches; $0$ structural lemma violations; max $K = 3$ |
| Cherry-heavy random tree search | $c = 22 \dots 30$, random trees with most leaves in cherries ($1{,}983, 1{,}128, 743, 540, 497$ distinct trees for $c = 22, 24, 26, 28, 30$), all labelings per tree | $0$ two-ear rigid; one single-ear rigid tree found at $c = 26$, all admit a two-ear witness |
| Random trees + simulated annealing | $c = 14 \dots 30$ random trees + annealing | no counterexample. WEAK test: $1$–$14$ trees per $c$; failed to find even the known $c = 18$ rigid examples |
| Exhaustive cubic graph scan (`geng`) | all $3$-connected cubic graphs for $n = 6 \dots 18$, all even peripheral $(C, e)$ | pair counts for $n = 6 \dots 18$: $48, 60, 540, 2{,}188, 23{,}346, 233{,}580, 4{,}066{,}100$ (matches known counts); $1$ without single-ear witness ($n = 18, c = 10$, tree); $0$ without two-ear witness |
| Same, Lemma K hypothesis | $n = 14$: $112$, $n = 16$: $288$, $n = 18$: $33{,}292$ $(C, e)$; max $K = 5$ | $0$ violations |
| Same, tree bridge | $n = 6, 10, 14, 18$: $48, 396, 10{,}840, 1{,}227{,}810$ $(C, e)$ | $0$ violations |
| Random cubic graphs + Lemma K scan | $n = 14 \dots 24$, $6{,}000$ random graphs with $\ge 4$ odd cherries ($5{,}269$ are $3$-connected) | $81{,}132$ $(C, e)$ satisfying hypothesis, max $K = 6$, $0$ violations |

Independence note: The author's abstract-search programs were read only after the auditor's own counts were produced. The definition of the $F_m$ family was taken from the author's description prior to running the corresponding test mode. The condition list (C0)–(C3) was taken from the proof and independently re-derived. In the Lemma K graph tests for $n \le 18$, all but one pair satisfying the hypothesis already admit a single-ear witness; the real test of Lemma K's two-ear strength comes from the single-ear rigid examples at $c = 10, 18, 26$.

## 4. Editorial suggestions (typos; do not affect the verdict)

1. Lemma 3.6: state "$c \ge 4$" explicitly (in the $c = 3$ star, cherries are not disjoint).
2. §4 definition: note explicitly that independence of "odd cherry vertex" from $e$ holds when $c$ is even.
3. The `[GAP-3]` sentence in the initial draft ("single-ear rigid trees occur only at $c = 3$ and $c = 10$") was FALSE: $c = 18$ is a counterexample. The author fixed this in the updated draft. Theorem A does not use this sentence. If quoted elsewhere, it should be corrected there as well.

*(In the clean public edition, these fixes have been integrated into `proof-even-c-tree-bridge.md`.)*

## 5. Final verdict

**Theorem A: NOT REFUTED.** For $c \le 24$, it is also confirmed by direct exhaustive enumeration independent of the structural lemmas and the abstract search; for $c \ge 26$, it rests on combining Lemma 3.6 (by hand) with Proposition 4.2 (finite enumeration; two programs by the author and a third independent program by this auditor).

**Weakest step:** The $K = 4$ row of Proposition 4.2 is a computer output rather than a hand-checkable proof, with no formal (Lean) verification.

**Out of scope:** §2 (Proposition 2.1) was outside the requested scope; §6–§9 (Lemmas 6.x, 7.x, Proposition 8.1, exact-$2$ tables) were read but not audited. The theorem gives only $\bmod 4$; exact difference $2$, odd $C$, and cyclic bridges remain open. No human expert review or literature novelty search was performed.
