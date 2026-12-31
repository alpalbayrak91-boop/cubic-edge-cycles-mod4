VERDICT: Theorems 1, 2, 3, Corollary 3.2, and Proposition 4 NOT REFUTED (0 errors; 1 repaired minor gap; 4 typos). Theorem 1 relies on [LM] 4.3 and 4.4, Theorem 3 on computer-assisted Lemma K, and Proposition 4 on finite computation. NO human expert review.

# Bipartite cyclic bridges and Theorem 3: independent adversarial audit

December 24, 2026 · DRAFT.

**Audited file:** `proof-bipartite-bridge-with-cycle-and-theorem-3.md` (`COMMITMENTS.sha256` hash: `70904dba945119dcd311f5ce52aee527b4ba49089918c317438545fd4486d9bc`, unchanged at start and end of audit). The author's code was not read; however, the proof text and its reported numbers were read before writing the auditor's own code — independence is at the code level.

## 1. Verdict table

| Statement | Verdict | Basis |
|---|---|---|
| Theorem 1 ($c$ even, $B$ bipartite and cyclic: $D \equiv 0$ ear) | NOT REFUTED | steps re-derived by hand; conditional on [LM] 4.3 and 4.4 |
| Theorem 2 ($c$ odd, bipartite, with $Z_4$: $D \equiv 1$ and $3$ on same $(i, j)$) | NOT REFUTED | by hand, no external theorem |
| Theorem 3 ($c$ even, $c \ge 4\mu + 14$: at most two ears) | NOT REFUTED | by hand + Lemma K ($K = 4$ row is computer output) |
| Corollary 3.2 ($c$ even, $\mu = 1$) | NOT REFUTED | $c \ge 18$ Theorem 3; $c = 4 \dots 16$ independent exhaustive count: $0$ |
| Proposition 4 ($k \le 11$, types 1/2/4) | NOT REFUTED | branch shapes by hand; run bound via independent program: $0$ at $N = 6$ |

## 2. External theorems: transcription check

Primary text: Lyngsie–Merker, *Cycle lengths modulo $k$ in large $3$-connected cubic graphs*, Adv. Comb. 2021:3 (arXiv:1904.05076).
- **4.3 verbatim:** "Let $G$ be a $2$-connected subcubic graph and $x, y, z \in V(G)$. If $d(v) = 3$ for all $v \in V(G) \setminus \{x, y, z\}$, then there are two $x - y$ paths $P_1, P_2$ with $1 \le |E(P_1)| - |E(P_2)| \le 2$." Transcription CORRECT.
- **4.4 verbatim:** "Let $x_1, x_2, y, z$ be four distinct vertices of degree $2$ in a $2$-connected graph $G$. If $d(v) = 3$ for all $v \in V(G) \setminus \{x_1, x_2, y, z\}$, the vertices $x_1, x_2$ are not adjacent, and $x_1, x_2$ are not opposite vertices in a $4$-cycle in $G$, then there are two $x_1 - x_2$ paths $P_1, P_2$ with $|E(P_1)| - |E(P_2)| \in \{1, 2\}$." Transcription CORRECT.
- The proofs of [LM] were not checked line by line here. Small test ($n \le 12$, all qualifying $2$-connected graphs): $0$ violations for 4.3 and 4.4 ($8{,}651$ pairs for 4.4). In the configurations excluded by 4.4, pairs without such two paths genuinely exist; the hypothesis is necessary.

## 3. Step-by-step audit

| Step | Verdict | Note |
|---|---|---|
| Lemma 1.1 | CORRECT | in the chord case $Z'$ is also a genuine cycle (the other arc has at least $2$ edges) |
| Lemmas 1.2, 1.3 | CORRECT | a vertex carrying two leaves is counted with multiplicity |
| Lemma 1.4 | CORRECT | contracted graph is simple, $3$-connected; $G[W]$ is $2$-connected with EXACTLY three degree-$2$ vertices. Difference $1$ is ruled out by bipartiteness. Extensions lie outside $W$, paths lie inside $B$ and are vertex-simple; since $D$ is symmetric ($|i - j|$), the ordering $i < j$ causes no issue |
| Lemma 1.5 (a) | CORRECT | since $j$ is non-extremal, there is a $k$ on the opposite side of $j$ from $y$ |
| Lemma 1.5 (b) | CORRECT | rerouting step: a path from $u_l$ can enter $w$ only through $w_1, w_2$. Boundary cases such as $v = w_1$ also work |
| Lemma 1.6 | CORRECT | "$U$ and $U'$ intersect, $W$ and $W'$ intersect in $M$, hence nested" |
| T1 (I) | CORRECT | $k - 2\delta \equiv 0 \pmod 4$ |
| T1 Step 1, $4 \mid k$ | CORRECT | four subcases complete. If $\bar{P} = \emptyset$, the middle bullet also holds ($Q$ would be leaf-free); the text states this only for (c): TYPO |
| T1 Step 1, $k \equiv 2 \pmod 4$ | GAP (minor, repaired) | see below |
| T1 Step 2 | CORRECT | $U \cap B$ acyclic with cut size $3$: single vertex |
| T1 Step 3 | CORRECT | all class distributions for $c = 6$ and $c = 4$ checked by hand. Hypotheses of 4.4 hold: $B$ has exactly four degree-$2$ vertices, no bridge edge, subcubic, hence $2$-connected. Adjacency (length $1$) and being opposite in a $4$-cycle (length $2$) are excluded because all paths have length $\equiv 3 \pmod 4$ |
| T2 | CORRECT | case where $x$ is a leaf $u_i$ is unstated; since $c \ge 3$ it cannot separate: TYPO |
| T2 "Remaining" paragraph | CORRECT | reduction only; correctly marked as open |
| T3 bad count $\le 2\mu$ | CORRECT | each pruned piece attaches to a distinct $b_j$ by a single edge; injection holds |
| T3 types of $Q(j)$ | CORRECT | a single-leaf $Q(j)$ reached through a degree-$2$ chain falls into type (2) |
| T3 count | CORRECT | $K \ge c/2 - 3 - 2\mu \ge 4$ is equivalent to $c \ge 4\mu + 14$. $\mu$ is the cyclomatic number (independent cycle count, $|E| - |V| + 1$), not total number of cycles: TYPO |
| Lemma K (`proof-even-c-tree-bridge.md` 4.1–4.3) | CORRECT | necessary conditions re-read; independent scan gives $4, 72, 16, 0$ for $K = 1 \dots 4$ |
| Local equation (§5) | CORRECT | |
| Proposition 4, branch shape | CORRECT | the phrase "its side branch contains a cherry" also requires noting the side branch cannot be a single leaf (that leaf's $D_j$ would have $\ge 2$ leaves): TYPO |
| Proposition 4, $k \le 11$ and $k \le 5$ | CORRECT | $5 + 5 + 2 = 12$ and $5 + 1 = 6$; since $k$ is odd, $11$ and $5$ |

**Single gap (T1 Step 1, $k \equiv 2 \pmod 4$, purity of $R$).** The text assumes the exit $f_\varepsilon^P$ connects $M_\varepsilon$ to $R$, without showing its endpoint in $M$ actually lies in $M_\varepsilon$ (it could a priori lie only in $M_{\varepsilon'}$ for the other parity).
*Repair:* If the endpoint is not in $M_\varepsilon$, it lies in $M_{\varepsilon'}$. Since the edge leaving $M$ lies in $H_{\varepsilon'}$, it belongs to $F_{\varepsilon'}$; but the four edges were shown to be pairwise distinct one line earlier. Contradiction. The result is unaffected. *(In the clean public edition, this repair and the four typos have been integrated into `proof-bipartite-bridge-with-cycle-and-theorem-3.md`.)*

**Targeted checks.** (a) Hypotheses of [LM] hold in both applications. (b) Between same-phase endpoints all $D$ are even; bipartiteness yields both this and that difference $1$ is impossible; difference $2$ forces one of the two $D$'s to be $0 \pmod 4$. (c) Paths lie in $B$ as unions of disjoint segments. (d) Counts are correct.

## 4. Independent computation

**All $3$-connected cubic graphs, all $(e, C)$.** Even/odd totals match known counts ($n = 16$: $233{,}580 / 261{,}614$).

| $n$ | graphs | T1 hypothesis | T1 violations | T2 hypothesis | T2 violations |
|---|---:|---:|---:|---:|---:|
| 6 | 2 | 0 | 0 | 0 | 0 |
| 8 | 4 | 40 | 0 | 3 | 0 |
| 10 | 14 | 72 | 0 | 68 | 0 |
| 12 | 57 | 870 | 0 | 179 | 0 |
| 14 | 341 | 2,834 | 0 | 3,958 | 0 |
| 16 | 2,828 | 66,292 | 0 | 23,889 | 0 |
| **total** | | **70,108** | **0** | **28,097** | **0** |

Only $c = 4, 6, 8$ appear among T1-hypothesis pairs here; larger $c$ is probed by the tests below.

**Bridge-first exhaustive backtracking.**

| Test | Scope | Result |
|---|---|---|
| Unicyclic $B$, all orderings, no $D \equiv 0$ ear | $c = 3 \dots 11$, plus $c = 12, 14, 16$ ($908; 4{,}766; 25{,}788$ bridges) | $0$ for even $c$; unique exception $c = 5$ ($16$ labelings) |
| Theorem 2 violation | bipartite with $Z_4$, all $\mu$, $|B| \le 11$, odd $c = 3 \dots 11$ | $0$ |
| **Core mechanism of T1: SPARSE labels** (order and $\bmod 4$ residue only) | bipartite cyclic $B$, $|B| \le 11$ all $\mu$, $|B| = 12$ with $\mu \ge 2$ | class sizes without $D \equiv 0$ are only $(2,2), (2,3), (3,3)$; $0$ for $c \ge 7$. Matches Steps 1–2 exactly |
| Non-bipartite $B$, dense labels, even $c$ | $|B| \le 11$, all $\mu$ | $0$ (no counterexample for open GAP-1 either) |
| Intermediate count of Theorem 3 | $11{,}656$ of $18{,}200$ non-bipartite sparse rigid examples, $36{,}910$ spanning trees | $\text{bad} \le 2\mu$ and $K \ge |X| - 3 - \text{bad}$: $0$ violations |
| Proposition 4 branch shape | $\mu = 1$, $|Z|$ odd subset of the same examples | all ordinary gates are type 1, 2, or 4 |
| Proposition 4 run bound | $k \equiv 1, 3 \pmod 4$, $N = 1 \dots 7$, types 1/2/4 | $11$ type sequences at $N = 5$ (at least four type 1), $0$ at $N = 6$ and $7$ |

Limits: The intermediate structure check randomly sampled $6{,}000$ of $12{,}544$ examples at $|B| = 9$. Theorem 3 itself ($c \ge 18$) was not tested directly, only its intermediate inequality.

## 5. Four theorems of a parallel working note (post-audit comparison)

A parallel working note was examined after finishing the main proof reading (an additional section was added during the audit, but the statements of its four theorems did not change; the note's numerical tables were not re-audited).

| Theorem | Verdict | Note |
|---|---|---|
| 1 ($c$ even, bipartite, unicyclic) | NOT REFUTED, steps CORRECT | $\mu = 1$ case of Theorem 1 without external theorems |
| 2 ($c$ odd, $B = C_c$) | NOT REFUTED; GAP in proof (repaired) | see below; computation for $c = 3, 5, 7, 9, 11$: both residues always occur |
| 3 ($c$ odd, unicyclic, $4 \mid |Z|$) | NOT REFUTED, steps CORRECT | special case of Theorem 2 |
| 4 (bipartite, $3$-gate block) | NOT REFUTED, steps CORRECT (with [LM] 4.3) | special case of Lemma 1.4; evenness of $c$ is not used |

**Gap in Theorem 2 (Case A, $c = 5$).** The text claims "if $x = 2$ then $\theta(2) = 0$"; since the residue is $0 \pmod 4$, $\theta(2) = 4$ is also possible. Missing case: $2 \in E$ and $\theta(2) = 4$. If the third element of $E$ is $1$, then $\theta(1) = 1 < 4$, contradicting monotonicity. If it is $3$ or $4$, then $1 \in O$ and $\theta(1) = 4$ ($0$ is taken), colliding with $\theta(2)$. The statement stands.

**Typo:** The count "$1{,}092$ graphs of type $F_m / \mathrm{TL}_c + 1$ edge" omits the $528$ graphs of type $F_8$ from an earlier section ($136 + 528 + 956 = 1{,}620$).

**Is there a contradiction? NO; both are correct.** The parallel note states that a $4$-gate block can be LOCALLY rigid. The main proof does not search for two paths inside the block: it accepts a $4$-exit region $M$, then uses label order (the median rule, Lemmas 1.5–1.6) to reduce each phase class to at most $3$ elements. This leaves $c \le 6$, which color counting and [LM] 4.4 close.

$Q_3 - 2e$ illustrates this. Same-phase gate pairs are opposite vertices of a $4$-cycle, precisely the configuration excluded by 4.4. Since paths between them have length $\equiv 2 \pmod 4$, the label difference must be $0 \pmod 4$; for $c = 4$ with labels $0 \dots 3$, this is impossible. Computation: the unique $8$-vertex sparse rigid bridge is exactly $Q_3 - 2e$ ($48$ solutions, every one having a pair with difference $0 \pmod 4$), with $0$ dense-labeled solutions.

The parallel note's remark "blocks with $4$ or more gates remain open" is closed for bipartite $B$ and even $c$ by Theorem 1 (conditional on [LM]). It remains open for non-bipartite $B$.

## 6. Weakest steps

1. Theorem 1: [LM] 4.4 (only in the final $c = 4$ case) and 4.3 (Lemma 1.4). Their proofs were not audited here; tested for $n \le 12$.
2. Theorem 3 and Corollary 3.2: the $K = 4$ row of Lemma K is not a hand-checkable proof, but a finite program output (now confirmed by multiple independent implementations).
3. Proposition 4: non-existence at $N = 6$ is a program output.

## 7. Open items

- GAP-1: $c$ even, $B$ contains an odd cycle, single ear. (Theorem 3 gives only two ears and large $c$.)
- GAP-2a: $c$ odd, $B$ bipartite, all $G$-peripheral cycles $\equiv 2 \pmod 4$. For $n \le 16$: $2{,}289$ pairs, $0$ without witness.
- GAP-2b: $c$ odd, $B$ non-bipartite. For $n \le 16$: $0$ without witness.
- For two ears: $c = 14 \dots 20$ at $\mu = 2$ (non-bipartite $B$); for $\mu \ge 3$, the range $c < 4\mu + 14$ outside exhaustive enumeration.
- Ruling out large branches carrying $0$ or $c - 1$ in unicyclic bridges with odd $|Z|$.
- Auditing the proofs of [LM], literature novelty search, and human expert review were not performed.
