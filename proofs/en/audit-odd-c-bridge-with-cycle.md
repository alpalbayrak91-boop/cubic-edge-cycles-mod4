VERDICT: Theorem 5, Theorem 6, Corollary 7, and Lemma 7.1 NOT REFUTED ($0$ errors; $1$ minor repaired gap; $3$ typos); non-bipartite $\mu \ge 2$ bridges remain open as stated in the file. NO human expert review.

# Odd $c$, cyclic bridges (Theorems 5–6): independent adversarial audit

December 25, 2026 · DRAFT.

**Audited file:** `proof-odd-c-bridge-with-cycle.md` (`COMMITMENTS.sha256` hash: `950f5c9a69734d9e1c24f23f9ea175471f0ad5904af86cf31822dd44d2d479d2`, unchanged at start and end of audit). The author's code was not read. The proof text and its reported numbers were read BEFORE writing the auditor's own code: independence is at the code level, not at the level of blindness to results.

## 1. Verdict table

| Statement | Label | Verdict | Basis |
|---|---|---|---|
| §1: (R), Kraft (K), $\bmod 15$ | – | CORRECT | by hand |
| §1: $Z$ can be chosen in any cyclic $2$-edge-connected component of $B$ | – | CORRECT | replacement stays inside $Z \cup Y$-path ($\theta$); also $6{,}697$ components at $n \le 14$, $0$ violations |
| Theorem 5 | PROVED | NOT REFUTED | all steps re-derived by hand (§2) |
| Lemmas 6.0, 6.1, 6.2, 6.3 | (PROVED) | CORRECT | by hand; 6.3 also computationally |
| Lemma 6.4 | (PROVED) | GAP (minor, repaired) | $(*)$ stated too generally (§3) |
| Lemmas 6.5, 6.6, 6.7 | (PROVED) | CORRECT | by hand + computation; two TYPOS (§4) |
| Reduction 6.8, Lemma 6.9 | (PROVED) | CORRECT | by hand + computation |
| Theorem 6, Corollary 7 | PROVED | NOT REFUTED | above + Theorem 2 |
| Lemma 7.1 | PROVED | NOT REFUTED | by hand; $4{,}785$ bridges at $n \le 14$, $0$ violations |
| "C2 holds with a single ear on these bridges, unconditional on GAP-2" | – | CORRECT | $c$ odd; $D \equiv 1$ and $3$ give lengths $c + 3$ and $c + 5$, two distinct even residues |
| `[GAP-2b']` | OPEN | properly labeled | no proof or counterexample in this audit either |

There are no statements labeled CONDITIONAL in the file. Nor are there external theorem calls: Lyngsie–Merker 4.3 and 4.4 are not used in Theorems 5–6 or in the results they invoke from `proof-bipartite-bridge-with-cycle-and-theorem-3.md` (Lemmas 1.1, 1.3, Theorem 2), so there are no external hypotheses to check. The proof of Theorem 2 was also re-read here (the fact that a leaf $u_i$ cannot separate is not written there; $c \ge 3$ suffices): no issue.

## 2. Theorem 5, step by step

| Step | Verdict | Checked point |
|---|---|---|
| 1(a), (b) | CORRECT | $k \equiv 2$: for even $\delta$ the two arcs differ by $2$, for odd $\delta$ they give the same residue; $|p - q|$ formula |
| 1(c), Menger | CORRECT | $Z$ chordless and $k$ even: in $H - O$, the unique neighbor of a vertex in $E$ is its exterior neighbor, so paths from $s$ are genuine legs. The separator cannot be $z \in E$, a leaf, or $t_A / t_{\bar{A}}$. The segment after $v$ lies outside $S_0$, so the common $v \to a$ segment is well defined |
| 1(c), $\{f_E, f_O\}$ | CORRECT | after its last vertex in $Z$, every path from $Z$ to a leaf is a leg; cut has at most $2$ edges in $G$ |
| 1(c), final count | CORRECT | legs of $O$ lie in components separate from $a$'s component; "$q$ between $p$ and $p'$" differs on the two arcs |
| 1(d), (e), (f) | CORRECT | in (f), $Z$ lies in a single branch of $Z'$; this branch carries both $E$- and $O$-branches |
| 2, parity of $m$, $\#\sigma - \#\rho$, $(\diamond)$, (N) | CORRECT | signs of $(\diamond)$ expanded by hand |
| 2, $O_\sigma$ and $E_\sigma$ nonempty | CORRECT | $\{b, b'\} = \{0, L\}$ would have to lie in every $O$-branch, and there are at least three $O$-branches |
| 2, branch of type (ii) exists | CORRECT | if $A$ has no $\rho$, then $E = E_\sigma$, giving the required $p, p'$ |
| 3 | CORRECT | $y \pm 1$ lies inside the interval and in $\bar{A}$ |
| 4 | CORRECT | alternating $\pm 1$ sum lies in $\{0, \pm 1\}$; required value is $3 \pmod 5$ |

## 3. GAP (minor, repaired): Lemma 6.4, $(*)$

**Location.** "$(*)$ … the other side … is a single element, the maximum of the $W$-part below the node."

**Reason.** It is true that the other side contains no elements of $Y$ and that all its elements exceed all elements of $Y$ below the node. That it is a single element follows ONLY when the $W$-part below the node is a CONTIGUOUS interval. If not contiguous, the claim is false: a node with $\{0, o + 1\}$ on one side and $\{o + 2, o + 4\}$ on the other does not violate the ordering condition ($o + 3$ sits elsewhere).

**Repair.** Add "when the $W$-part is a contiguous interval" to the "single element" clause: if $x < x'$ lay on the other side, then $x + 1 \in Y$ would lie below the node and be greater than $x$. Every use was checked individually: the root (all of $W$), $X^0 \cup (W \setminus \max W)$ in $(\alpha)$, and $U \supset W$ and $T \supset W'$ in $(\beta)$: in all of them the $W$-part is contiguous. The uses for $\{\max W\}$ in $(\alpha)$ and $\{u\}$ in $S$ rely only on the "other side $\subset W \cap X$" part of $(*)$. The result is unaffected. *(In the clean public edition, this repair and the three typos below have been integrated into `proof-odd-c-bridge-with-cycle.md`.)*

## 4. Typos

1. Lemma 6.7: "if $x > y$ ($x$ odd, $y$ even)." If $\mathcal{E}$ lies completely below $\mathcal{O}$, one can also have $x$ even and $y$ odd. The computation only uses opposite parities; $x > y$ never occurs in (I), and (II) assumes $o < e$. Harmless.
2. Lemma 6.6, $N = \emptyset$: the phrase "the immediately following label is outside" makes no sense if the smallest exterior label is $L$. In that case there is only one exterior label, so $k = 2$, which is excluded by $k \ge 3$. One sentence should be added.
3. Lemmas 6.1 (A1), (A2) and 6.2: the assumption "there is a label outside $Q$" ($k \ge 2$) should be stated explicitly.

## 5. Stress-tested points in Lemma 6.x

- 6.0: $\beta$ on both sides or one side; both cases complete. 6.3: when types have a single parity, $m$'s have the same parity, $h \equiv \max + H$.
- 6.4 case tree: root $>$ / root $<$ $(\alpha)$, $(\beta)$; $U \cap X^0$ empty / nonempty; depths $2$ and $3$ of $S$. No missing branch found. Mod 15: among $1 + \{1, 2, 4, 8\}$, the only power of $2$ is $2$.
- 6.6: distinction $q_0 < n_0$, $n_0 < q_0 < y$, $q_0 > y$ complete; oddness of $y$ in T2 follows from $s_y = 1$. 6.7(II): parities of $c_X, d_Y$, and $h$ recomputed for $\tau = 1$ and $3$.
- 6.8: deleted labels form a prefix or suffix; their count is a multiple of $4$ ($M, x - 1, o - 1 \equiv 0$). $m \bmod 4$, type, and $r$ are preserved.
- 6.9: reflection increments $\kappa$ by $1$ (so $\kappa = 1$ is valid); $\kappa' = 1$ propagates to all cherries; in "all singletons", the split between $k \equiv \tau$ ($U, V$) and $k \equiv \tau + 2$ (double cover) is complete.

## 6. Is label density used? YES

Sparse examples genuinely violate the theorems without density; the independent audit program finds them as well. Example (label:gate/$m \bmod 4$):
$c = 5, k = 3, \tau = 1$: $0{:}0/1,\; 1{:}1/3,\; 3{:}1/2,\; 5{:}1/3,\; 6{:}2/1$ ($2$ and $4$ missing). For odd $c = 5, 7, 9$, odd-$|Z|$ examples exist with $N = c + 2$ positions; for $c = 5$ and $7$, none exist with $N = c + 1$ (consistent with prior searches).

Where the proofs use density:
- Theorem 5: both phases nonempty (color counts $(c \pm 1)/2$); existence of labels $b + 1$, $1$, and $L - 1$ in Step 2; $y \pm 1$ in Step 3.
- Theorem 6: 6.3 ("intermediate labels lie in $Q$"), 6.5, 6.6 ("every label is in $X$, $Y$, or outside"), 6.7(I), labels $1$ and $4$ and "$1, 3, \dots, L' - 1$ are all $q$" in 6.9. The example above fails at 6.3: the ordinary branch is $\{1, 3, 5\}$, while the intermediate $2$ and $4$ are absent.

Thus sparse examples do not refute this proof.

## 7. Independent computations

| Test | Scope | Result | vs. author's count |
|---|---|---|---|
| Exhaustive cubic graph scan | all $3$-connected cubic graphs for $n = 8 \dots 18$, odd peripheral $C$, all $e$ | bipartite $945{,}466$, $\mu = 1$ and $|Z|$ odd $1{,}075{,}480$, other $1{,}879{,}194$ pairs; $0$ missing $D \equiv 1$, $0$ missing $D \equiv 3$ | match |
| Same, Lemma 7.1 | $n = 8 \dots 14$, all peripheral $C$ | $4{,}785$ bridges, $0$ violations | match |
| Exact unicyclic model | FULL model of unicyclic $B$ (actual tree, (1), (2)), dense labels: $c = 3 \dots 9$ all $k$; $c = 11, 13, 15$ all odd $k$ | $0$ solutions | consistent with prior searches for $c \le 15$ |
| Branch classification | 6.3, 6.5, 6.6, 6.7(I): $L = 2 \dots 12$, all $Q$ ($0 \notin Q, L \in Q$ by reflection), exterior labels independent | $0$ OTHER class; T2, T3, cherry, pure all appear | $L = 10, 12$ counts match |
| Steps 2–4 relaxed model | $k = 6, c = 6 \dots 13$; $k = 10, c = 11$ | $16$ per $(\varepsilon, \tau)$ at $c = 10$, $48$ at $c = 12$, $0$ elsewhere; all have a type (ii) branch, $0$ contiguity/alternation violations; $0$ with $\bmod 15$ Kraft | $c = 6, 8, 10$ match; $c = 12$ new |
| Reduction 6.9 scan | $k = 3 \dots 11$ (odd), $L' \le 2k + 2$ | $0$ solutions | match |

Sensitivity: the exact unicyclic model finds solutions on sparse labels; the positive classes in the branch classification and relaxed model are populated. The Reduction 6.9 scan produced no solution under any setting (including odd $L$ tests), so its sensitivity is NOT demonstrated, though $c \le 15$ is independently covered by the exact unicyclic model.

Correction log: an initial audit version of the unicyclic model had the parity condition inverted for $\tau = 0$ (even $c$); the sparse even-$c = 4, 6$ rows were re-run with the fixed version. All odd-$c$ rows used the same condition in both versions.

Not reproduced: $n = 22, 24$ and $c = 17, 19$ searches; the portion of the $F_m$ family outside $L \le 12$; the remark that "ordinary gate sequences extend arbitrarily on sparse labels" (unused in any proof).

## 8. Weakest steps

1. The hand-checked case tree of Lemma 6.4 (where the single gap was found) and the dependent $|Y| \ge 2$ branch of 6.6. Computational support covers $L \le 12$.
2. The $\mu \ge 2$ part of Theorem 5 relies on the Step 1(c)–(f) reduction. The only computation testing this is the graph-first enumeration ($n \le 18$); since the hypothesis never triggers there, only the conclusion — not the intermediate steps individually — was tested.
3. No novelty search or human expert review was performed.
