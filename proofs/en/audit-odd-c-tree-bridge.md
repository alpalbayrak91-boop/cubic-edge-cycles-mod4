VERDICT: GAP-2 proof (Theorem C: odd $c \ge 5$, $B$ a tree $\Rightarrow$ at most two ears) NOT REFUTED: $0$ errors, $1$ gap (minor, repair written and tested computationally), $4$ typos; computer-assisted proof, no human expert review.

# Odd $c$, tree bridge (Theorem C): independent adversarial audit

December 25, 2026 · DRAFT.

**Audited file:** `proof-odd-c-tree-bridge.md` (`COMMITMENTS.sha256` 16-hex prefix match: `3ce80cba454c8e96`).

## 1. Statement-by-statement verdict

Here "CORRECT" means "re-derived every step independently and found no error."

| Statement | Verdict | Basis |
|---|---|---|
| §1 setup: lengths, (S1)–(S3), (O1), (O2), reflection | CORRECT | by hand; also brute-force on graphs (§4.1) |
| Lemma 1 ($\alpha \equiv \beta \equiv 2 \pmod 3$) | CORRECT | by hand |
| Lemma 2 (at most one same-class cherry) | CORRECT | by hand, all subcases |
| Lemma 3 (at most three mixed cherries) | CORRECT (computer-assisted) | independent program: $K = 4 \to 0$ ($\tau = 1, 3$) |
| Lemma 4 ($c \ge 19 \Rightarrow$ triple arm) | CORRECT | by hand: $K \le 4$, branching tree has $2K - 3$ edges, $c \le 8 + 10 = 18$ |
| Lemma 5 ($X$ is an interval) | GAP (minor, repaired) | §2; counts matched by independent program |
| Corollary 5.1 ($0, L \in M$) | CORRECT | by hand |
| Lemma 6, Steps 1–6 | CORRECT | by hand, line by line (§3) |
| Theorem C | NOT REFUTED | above + independent $c = 5 \dots 17$ scan; additionally $c = 19$ |
| §5 combination: $B$ tree, $G \ne K_4 \Rightarrow$ (PE2) | CONDITIONAL | relies on Theorem A; not re-audited here (see `audit-even-c-tree-bridge.md`) |
| §6 table ($c = 5 \dots 17$) and §6 even-$c$ side check | CORRECT | all counts reproduced (§4.3) |
| §7 orbit counts ($1;\; 8 + 2;\; 12;\; 1{,}297 + 86;\; 1{,}088$) | CORRECT | identical counts (§4.3) |
| §7 $\mathrm{TL}_c$: single ear fails for all odd $c \ge 5$ | CORRECT | by hand; brute-force on graphs for $c = 5, 7, 9, 11$ |

External theorem calls: `proof-odd-c-tree-bridge.md` does not invoke Lyngsie–Merker 4.3/4.4 at all; no external hypotheses to check.

## 2. GAP 1: pendant length scanned for only two values without written justification

**Location.** Proof of Lemma 5: "edge to subdivide, subdivision position $\bmod 4$, pendant length, label order, and residue generate all configurations."

**Reason.** Pendant length $\bmod 4$ takes four values; the author's two abstract-search programs ($h \in \{1, 2\}$ and $h \in \{0, 1\}$) scan only two. The text does not mention this. As written, the claim "generate all" is incomplete.

**Repair (by hand).** Increase the pendant length of an added leaf $y$ by $2$, and shift $y$'s label by $2 \pmod 4$ without changing the linear order (multiples of $4$ can be inserted between labels, preserving order). For every pair involving $y$, both $d$ and $|\text{label difference}|$ change by $2 \pmod 4$, leaving $D$ unchanged; the crossing term $2(j_1 - i_2)$ changes by at most a multiple of $4$; since the parities of $d$ and the label are unchanged, the classes are unchanged; the topology is unchanged. Thus $h$ and $h + 2$ impose the exact same constraints and yield the exact same word, so $h \in \{1, 2\}$ suffices. If a second leaf attaches to the pendant edge of the first, placing the $2$-unit shift on the $y$-side segment of that edge gives the same bijection.

**Verification.** The independent program ran without reduction across all $h = 1 \dots 4$: $0$ words outside $M^* X^* M^*$ (§4.2). Restricting to $h \in \{1, 2\}$ reproduces the author's counts exactly.

Note (not a defect): the author's programs also subdivide cherry/arm leaf edges and $s_i s_{i+1}$ edges. This is a superset that includes structures impossible in $T'$, so it does not weaken the result. The reported counts ($21{,}036 / 474{,}169$) belong to this broader superset; stating this explicitly in the text is helpful. *(In the clean public edition, this repair and the editorial fixes below have been integrated into `proof-odd-c-tree-bridge.md`.)*

## 3. Editorial and scope notes

1. **Opening claim "every computation by two separate programs" overstates slightly.** At $c = 17$, the $988$ trees with $\ge 5$ cherries were scanned by only the first program on the author's side (§0 and §6 state this accurately). With this audit's scan, that slice has now passed a second independent program as well.
2. **"Both" in §6 for $c = 5, 7, 9$.** In the author's logs, the second program has runs only for $c = 11$ and $13$; no second-program trace for $c = 5, 7, 9$ appears in the files. The numbers themselves are correct (§4.3).
3. **§0 "oddness of $c$ enters ONLY in Lemma 1 ($0, L \in M$)".** Lemma 1's conclusion "neither class is empty" is also used in Lemma 2 ($\bar{X} \ne \emptyset$), so oddness enters there indirectly.
4. **Lemma 6 "$L \ge 7$ even":** this means $L \ge 8$, so $N = L - 1 \ge 6$ used in Step 5 holds. The result is unaffected.

Points stress-tested in Lemma 6 (all passed): Step 1 with $s_2 \in P_0, s_3 \notin P_0$; Step 2 with $g \notin \{a, a + 1\}$; Step 3 (XX) with $w = x + 1 < y$ and $i(w) \ne j$; (MM) with $w = \ell_2$ and $i(w) > j$; impossibility of both lower and upper $M$ in $H_j$; Step 5 closing $z > y$ via $(y, L)$ and reflection preserving index parity ($N + 1 = L$ even); Step 6 contradiction at $i = 1, 2$.

**Is label density genuinely used?** Yes. The abstract base structures are nonempty ($193$ structures), so Rigid$(\tau)$ can hold with sparse labels; the proof does not "refute" them. Density enters in Lemma 1 ($\alpha + \beta = 1$), Lemma 2 ($0, x + 1$, labels of $E$), Corollary 5.1, and Lemma 6 ($w = x + 1$, $X = [1, L - 1]$ in Step 4, Step 6). The sparse examples in `proof-bipartite-bridge-with-cycle-and-theorem-3.md` §6 are for cyclic bridges and are outside the scope of this proof.

**$3$-connectivity.** The proof only states "$T'$ is a tree with all internal vertices of degree $3$." The converse is also clean: every dense labeling with a tree bridge yields a $3$-connected cubic graph (verified on $420$ random examples), so the counts in the table correspond to genuine graphs.

## 4. Independent tests

The audit programs were written without reading the author's code and produced initial results independently. The author's two abstract-search programs were read afterward to explain count differences, and a matching subdivision mode was added solely to compare counts; the Lemma 5 verification itself used the unreduced raw mode.

### 4.1 Formulas
For $c = 4 \dots 10$, $60$ random densely labeled trees per $c$ ($420$ graphs): lengths of cycles through $e$ with one or two $B$-segments were enumerated by brute force and matched the sets given by the single-ear, serial, and crossed formulas. Even lengths in $\mathrm{TL}_c$: single ear gives only $c + 1$, two ears give only $c + 3$ ($c = 5, 7, 9, 11$).

### 4.2 Lemma 3 and Lemma 5 (with quartet disjointness criterion)
- Lemma 3, $\tau = 1$ and $3$: with labeled cherries, $K = 1, 2, 3, 4$ yield $1, 28, 48, \mathbf{0}$. Dividing out cherry labels ($K!$) and, at $K = 3$, the factor of adding $2$ to all three star arms gives $1, 14, 4, 0$: the author's parity-filtered counts.
- Lemma 5, raw (unreduced, only subdivisions possible in $T'$, $h = 1 \dots 4$), identical for $\tau = 1$ and $3$: base $464$; one added leaf $20{,}032$; $M$ then $X$ $194{,}816$; $M$ then any leaf $373{,}760$. In all cases $\ell_2, \ell_3$ are in the same class (base) and words outside $M^* X^* M^*$ count $\mathbf{0}$.
- Under the author's representation (subdividing all edges, $h \in \{1, 2\}$, modulo isomorphism and reflection): $193;\; 21{,}036;\; 5{,}787;\; 474{,}169$. All four match exactly.

### 4.3 Dense scan
Method: placing from the first class transition $t, t + 1$ outward to both sides, all cubic trees, all two-class labelings.

| $c$ | trees | (S1) only, $\tau = 1 / 3$ | (S1)–(S3), $\tau = 1 / 3$ |
|---|---:|---:|---:|
| 5 | 1 | 8 / 0 | 0 / 0 |
| 7 | 2 | 64 / 32 | 0 / 0 |
| 9 | 6 | 112 / 0 | 0 / 0 |
| 11 | 18 | 20,960 / 1,168 | 0 / 0 |
| 13 | 66 | 25,624 / 0 | 0 / 0 |
| 15 | 265 | – | 0 / 0 |
| 17 | 1,132 | – | 0 / 0 |
| **19** (not in author's table) | 5,098 | – | **0 / 0** |

Orbit counts: $1;\; 8 + 2;\; 12;\; 1{,}297 + 86;\; 1{,}088$. Non-empty sanity checks (even $c$, two-class): $c = 8, 12, \mathbf{16}$: $8$ at $\tau = 1$, $0$ at $\tau = 3$; $c = 10, 14$: $8$ at $\tau = 3$, $0$ at $\tau = 1$; all a single orbit with $M = \{0, L\}$. On the author's side $c = 16$ timed out; completed here (single program).

The $c = 19$ result tests the first "generic" value of the proof (where Lemmas 4–6 engage) end-to-end, independently of the lemmas.

## 5. Weakest step

The finite enumeration in Lemma 5. Its validity relies on the reduction "every structure is generated by adding a leaf" and on program execution; there is no hand-checkable or Lean-verified proof in this file. Three programs give identical counts and the $c = 19$ scan is consistent; nonetheless, this does not substitute for human refereeing or formal verification. No direct scan was run for $c \ge 21$. Novelty was not examined.
