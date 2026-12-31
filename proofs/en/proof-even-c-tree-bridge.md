# Even Peripheral Cycle, Tree Bridge, and Two Ears (Theorem A and Lemma K)

**Status:** Working note (December 24–25, 2026). Not peer-reviewed by human experts; no novelty claim is made. Computer-assisted steps and the scope of independent auditing are stated explicitly below.

**Summary.** The initial main question *(PE-even)* ("for every even peripheral cycle $C$ and every $e \in E(C)$, there exists a single ear with $D(R) \equiv 0 \pmod 4$") is **FALSE**: there is an $18$-vertex counterexample whose bridge is a tree ($c = 10$; the unique exception in the exhaustive enumeration for $n \le 18$). Moreover, the exception is not isolated: by **Proposition 2.1**, for every $m \equiv 0 \pmod 4$ there is an explicit counterexample family $F_m$ on $n = 4m + 2$ vertices ($18, 34, 50, \dots$) (proved by hand, case by case; verified computationally for $m \le 40$); hence a single ear fails infinitely often. Accordingly, the target was updated to "at most two disjoint ears," **(PE2)**.

The main result proved in this file (computer-assisted, every lemma written out): **Theorem A** — if $C$ is an even peripheral cycle and $G - V(C)$ is a tree, then for all values of $c$, using at most two disjoint ears from $C$ one obtains an even cycle of length $\equiv c + 2 \pmod 4$; thus $K1 \wedge K2$ holds at every edge of such a $C$ (the "even $C$, tree bridge" case of (PE2) is completely closed). Tools: the structural lemma for single-ear rigidity (number of mixed cherries $K \ge c/2 - 3$; by hand) and the "abstract cherry system" ($K \le 3$ under two-ear rigidity; exhaustive enumeration by independent programs), plus **Lemma K** valid for any bridge (if an even $C$ has four "odd cherry vertices," a two-ear witness exists).

Labels: **PROVED** (complete proof below) · **COMPUTED** (computer enumeration) · **DRAFT-PROOF** (written but not computationally tested) · **[GAP-n]** (open step).

## 0. Inventory: Status of Each Statement

| Statement | Status | Location |
|---|---|---|
| (PE-even) single ear with $D \equiv 0$ for every even peripheral $(C, e)$ | **FALSE** ($n = 18$, $c = 10$, tree bridge) | §2 |
| Proposition 2.1: family $F_m$ ($m \equiv 0 \pmod 4$; $n = 18, 34, 50, \dots$) gives counterexamples to (PE-even) | **PROVED** (by hand; $m \le 40$ COMPUTED) | §2 |
| (PE-even′) "unique exception is the $18$-vertex example" | true for $n \le 20$ (COMPUTED); **FALSE** in general ($n = 34$: three labeling orbits) | §2, §6 |
| Theorem A: $C$ even, tree bridge $\Rightarrow$ witness with at most two ears (all $c$) | **PROVED** (computer-assisted; audited in `audit-even-c-tree-bridge.md`) | §3–§5 |
| Lemma K: $C$ even, arbitrary bridge, $4$ odd cherry vertices $\Rightarrow$ two-ear witness | **PROVED** (computer-assisted; audited) | §4 |
| Proposition 8.1: $B$ a single cycle, $c$ even $\Rightarrow$ single-ear witness | **PROVED** (by hand) | §8 |
| Single-ear rigid tree labelings ($\tau = 0$): for $c \le 18$, only $c = 3, 10, 18$ | $c \le 24$ COMPUTED; full classification [GAP-3] | §6, §11 |
| $C$ odd, tree bridge $\Rightarrow$ two-ear witness ([GAP-2]) | **PROVED** (see also `proof-odd-c-tree-bridge.md` and dated addendum in §7) | §7 |
| Bridge with a cycle $\Rightarrow$ single-ear witness (PE-cyclic, [GAP-1]) | Partially closed (`proof-bipartite-bridge-with-cycle-and-theorem-3.md`, `proof-odd-c-bridge-with-cycle.md`); general case OPEN | §8 |
| (PE2★) every peripheral $(C, e)$: $\le 2$ ears give two even cycles differing by EXACTLY 2 | $n \le 18$ COMPUTED; no proof [GAP-4] | §9 |
| Edges having no peripheral cycle with a single-ear witness $= TL_c$ family ($n = 4k$) | $n \le 20$ COMPUTED + hand verification for the family | §9 |
| (Q) and Lemma Q-Parity: if $e = xy$ lies in no triangle and $x$ lies in a $4$-cycle avoiding $e$, then $K1^\star(e)$ | **PROVED** (dated addendum, December 25, 2026; $n \le 20$ COMPUTED) | §13 |

*Note (dated addenda, December 25, 2026):* The `[GAP-2]` closure note in §7 and §10 and the `(Q)` / `Lemma Q-Parity` section in §13 were added after the main Theorem A audit (`audit-even-c-tree-bridge.md`); `audit-even-c-tree-bridge.md` audited §1 and §3–§5 on earlier pre-commitment drafts (§2 / Proposition 2.1 was outside the requested scope, and §6–§9 were read without audit).

## 1. Setup, Length Formulas, Rigidity Conditions

Let $G$ be a 3-connected cubic graph, $e = st \in E(G)$, $C$ a peripheral cycle through $e$ (chordless, $G - V(C)$ connected), $c = |C|$, $P = C - e = u_0 \dots u_L$ ($L = c - 1$, $u_0 = s$, $u_L = t$), $B = G - V(C)$ ("bridge"), and $b_i$ the unique neighbor of $u_i$ in $B$.

**Ear** $(i, j, R)$: $i < j$ and $R$ a $b_i$–$b_j$ path in $B$ (if $b_i = b_j$, $R$ is a single vertex, $|R| = 0$); $D(R) := |R| - (j - i)$. Two ears are **disjoint** if $R_1$ and $R_2$ are vertex-disjoint; **serial** if $j_1 < i_2$; **crossing** if $i_1 < i_2 < j_1 < j_2$.

**Lemma 1.1 (lengths; PROVED).** (a) Single ear: $e \cup P[0, i] \cup u_i b_i R b_j u_j \cup P[j, L]$ is a cycle of length $c + 2 + D$. (b) Disjoint serial pair: length $c + 4 + D_1 + D_2$. (c) Disjoint crossing pair: $e$, $P[0, i_1]$, ear 1, traversing $P$ backwards from $u_{j_1}$ to $u_{i_2}$, ear 2, $P[j_2, L]$ form a cycle of length $c + 4 + D_1 + D_2 + 2(j_1 - i_2)$.

*Proof.* Vertex/edge count: (a) $1 + i + (|R| + 2) + (L - j)$. (b) the same, twice. (c) $1 + i_1 + (|R_1| + 2) + (j_1 - i_2) + (|R_2| + 2) + (L - j_2) = c + 4 + |R_1| + |R_2| + i_1 + j_1 - i_2 - j_2 = c + 4 + D_1 + D_2 + 2(j_1 - i_2)$. The vertices are distinct: the segments $[0, i_1], [i_2, j_1], [j_2, L]$ of $P$ are disjoint, and the $R$'s are disjoint. Two nested ears ($i_1 < i_2 < j_2 < j_1$) cannot be used together in a single cycle. $\square$
*(COMPUTED: $6{,}569$ explicit cycle constructions, with dense and sparse labelings; all agree with the formula.)*

**Rigidity.** "$e$ is rigid": all even cycles through $e$ have the same residue $r \pmod 4$ (weaker, direct form: using at most two disjoint ears from $C$, no even cycle of length $\equiv r + 2 \pmod 4$ arises). Set $\tau := r - c \pmod 4$. By Lemma 1.1:
- **(S1)** for every ear, $D \not\equiv \tau$;
- **(S2)** for every disjoint serial pair, $D_1 + D_2 \not\equiv \tau + 2$;
- **(S3)** for every disjoint crossing pair, $D_1 + D_2 + 2(j_1 - i_2) \not\equiv \tau + 2$ (all mod 4).

"$\text{Rigid}_2(\tau)$": $\text{(S1)} \wedge \text{(S2)} \wedge \text{(S3)}$. "S1-rigid": (S1) only.
- If $c$ is even, $C$ itself is even, $r \equiv c$, **$\tau = 0$**; a witness is an even cycle of length $\equiv c + 2 \pmod 4$: a single ear with $D \equiv 0$, or a serial pair with $D_1 + D_2 \equiv 2$, or a crossing pair with $D_1 + D_2 + 2(j_1 - i_2) \equiv 2$.
- If $c$ is odd, $\tau \in \{1, 3\}$; a witness is two even cycles of different residues; with single ears, the set of $D$ values contains both $1$ and $3 \pmod 4$.

**Tree model.** When $B$ is a tree, $T' := G - E(C)$ is a tree whose leaves are $u_0, \dots, u_L$ and whose internal vertices (those of $B$) have degree 3; $|B| = c - 2$, $n = 2c - 2$. We identify leaves with their labels ($0..L$); $d = T'$-distance. The ear $(i, j)$ is unique: $D_{ij} = d(i, j) - 2 - (j - i)$; two ears are disjoint $\Longleftrightarrow$ their $T'$-paths are vertex-disjoint. **Cherry:** two leaves with a common neighbor (a leaf $p$ of $B$ with two attachments; ear $R = \{p\}$, $D = -g$, $g =$ label difference). **Sparse model** (for testing and statement generality only): labels are distinct integers; the lemmas of §3–§4 do not use consecutiveness of labels.

## 2. (PE-even) FALSE: The 18-Vertex Counterexample and the Infinite Family $F_m$

- `graph6`: `Qs?G@DI@?g?GO@?aCAG_?A?c?SO`; `nauty` canonical form `Qs?GGO@?_G@?OHCBAI@D?GC@?GG`.
- $C = u_0 \dots u_9$, $e = u_0 u_9$; bridge is an 8-vertex tree $T$: central edge $z z'$; $z' \sim a, q_1$; $a \sim u_0, p_1$; $p_1 \sim u_3, u_8$; $q_1 \sim u_4, u_7$; $z \sim a', q_2$; $a' \sim u_9, p_2$; $p_2 \sim u_1, u_6$; $q_2 \sim u_2, u_5$. Cherries $\{3, 8\}, \{4, 7\}, \{2, 5\}, \{1, 6\}$; single leaves $0$ and $9$. Phase classes (§3): $\{0, 3, 4, 5, 6, 9\}$ and $\{1, 2, 7, 8\}$.
- All single-ear $D$ values: $\{-7, -6, -5, -3, -2, -1, 1, 2, 3\}$; mod 4: $\{1, 2, 3\}$. **There is no $D \equiv 0$ ear.** Even cycle lengths from single ears are $\{6, 10, 14\}$ (all $\equiv 2 \pmod 4$).
- A two-ear witness **exists**: serial ears $(0, 1)$ [$D = 3$] and $(3, 8)$ [cherry, $D = -5$]: length $10 + 4 + 3 - 5 = 12$; together with $C$, lengths $10$ and $12$ (exact difference 2). Even lengths using at most two ears are $\{6, 10, 12, 14, 16, 18\} =$ all even cycle lengths through $e$ (brute force). Hence $K1^\star$ holds at this edge.
- Checks: (1) Backtracking: among the $11$ trees at $c = 10$, one has $32$ rigid labelings; the tree's automorphism group has order $32$ and acts freely on the labelings, so it is unique up to automorphism. (2) The graph was constructed and verified by brute force to be 3-connected and cubic, with all ear paths and all cycles through $e$ checked. (3) Out of $328$ pairs $(e, \text{even peripheral } C)$ in this graph, $1$ lacks a single-ear witness. (4) Exhaustive count at $n = 18$: among $4{,}066{,}100$ pairs $(C, e)$ with $C$ even, exactly $1$ pair has no $D \equiv 0$ ear.
- Note: the reflection $i \mapsto 9 - i$ swaps the two halves of the tree; this example is the $m = 4$ member of the family below.

**Proposition 2.1 (infinite counterexample family; PROVED, by hand).** Let $m \ge 4$, $m \equiv 0 \pmod 4$, $L = 2m + 1$. Define $F_m$: spine path $s_1 \dots s_m$; attached to each $s_t$ is a cherry parent $p_t$; the leaf labels of $p_t$ are $\{t + 2, L - t\}$ for $1 \le t \le m - 2$, $\{2, m + 1\}$ for $t = m - 1$, and $\{1, m + 2\}$ for $t = m$; in addition, single leaf $0$ at $s_1$ and single leaf $L$ at $s_m$. Set $G_m := F_m +$ the cycle $C$ traversing the leaves in label order ($c = 2m + 2 \equiv 2 \pmod 8$, $n = 4m + 2$), $e = u_0 u_L$. Then $G_m$ is cubic and 3-connected, $C$ is an even peripheral cycle, the bridge is a tree, and **no single ear has $D \equiv 0 \pmod 4$**. ($m = 4$: the §2 example; $m = 8$: $n = 34$.)

*Proof.* Distances: same cherry $2$; leaves of distinct cherries $s_t \neq s_u$ have distance $|t - u| + 4$; $0$ to $s_t$'s cherry: $t + 2$; $L$ to $s_t$'s cherry: $m - t + 3$; $d(0, L) = m + 1$. $D = d - 2 - |\text{label difference}|$. Using $m$ even and $m \equiv 0 \pmod 4$, all pair types are:
(1) same cherry: $D = -g$, $g = 2m - 1 - 2t, m - 1, m + 1$: odd.
(2) $1 \le t < u \le m - 2$: $(t+2, u+2)$ and $(L-t, L-u)$: $D = 2$; $(t+2, L-u)$ and $(L-t, u+2)$: $D = 2u + 3 - 2m$: odd.
(3) $t \le m - 2$ with $s_{m-1}$ ($d - 2 = m + 1 - t$): $(t+2, 2)$: $D = m + 1 - 2t$ odd; $(t+2, m+1)$: $D = 2$; $(L-t, 2)$: $D = 2 - m \equiv 2$; $(L-t, m+1)$: $D = 1$.
(4) $t \le m - 2$ with $s_m$ ($d - 2 = m - t + 2$): $(t+2, 1)$: $D = m + 1 - 2t$ odd; $(t+2, m+2)$: $D = 2$; $(L-t, 1)$: $D = 2 - m \equiv 2$; $(L-t, m+2)$: $D = 3$.
(5) $s_{m-1}$ with $s_m$ ($d - 2 = 3$): $(2, 1)$ and $(m+1, m+2)$: $D = 2$; $(2, m+2)$ and $(m+1, 1)$: $D = 3 - m$ odd.
(6) $0$ with $s_t$'s cherry ($d - 2 = t$): $(0, t+2)$: $D = -2$; $(0, L-t)$: $D = 2t - 2m - 1$ odd; $t = m - 1$: $(0, 2)$: $m - 3$ odd, $(0, m+1)$: $-2$; $t = m$: $(0, 1)$: $m - 1$ odd, $(0, m+2)$: $-2$.
(7) $L$ with $s_t$'s cherry ($d - 2 = m - t + 1$): $(t+2, L)$: $D = 2 - m \equiv 2$; $(L-t, L)$: $D = m + 1 - 2t$ odd; $t = m - 1$: $(2, L)$: $3 - 2m$ odd, $(m+1, L)$: $2 - m \equiv 2$; $t = m$: $(1, L)$: $1 - 2m$ odd, $(m+2, L)$: $2 - m \equiv 2$.
(8) $(0, L)$: $D = m - 1 - (2m + 1) = -m - 2 \equiv 2$.

In all cases $D \not\equiv 0 \pmod 4$. 3-connectivity: a tree with internal vertices of degree 3 $+$ a cycle through its leaves is always 3-edge-connected (deleting two $C$-edges, one $C$-edge $+$ one tree edge, or two tree edges leaves the graph connected because every component of $T'$ minus two edges contains a leaf); for a cubic graph this is equivalent to 3-connectivity. $\square$

**Addendum (PROVED, by hand): two ears give exact difference 2 in $F_m$.** The ear $(0, 1)$ (path $s_1 \dots s_m, p_m$; $D = (m + 2) - 2 - 1 = m - 1$) and the cherry at $s_t$, $t = m/2 - 1$ ($R = \{p_t\}$, $D = -(2m - 1 - 2t) = -(m + 1)$) are serial and disjoint: length $c + 4 + (m - 1) - (m + 1) = c + 2$. Thus in $G_m$, cycles of lengths $c$ and $c + 2$ pass through $e$: $K1^\star$ holds at these edges (at $m = 4$, the $12$-cycle of §2).

*COMPUTED:* For $m = 3..40$, all $D$ values were computed directly: no $D \equiv 0 \Longleftrightarrow m \equiv 0 \pmod 4$ ($m = 4, 8, \dots, 40$); for $m \le 16$, both residues occur with at most two ears (consistent with Theorem A). Exhaustive search at $c = 18$ ($n = 34$) found $3$ orbits (each of $512 = |\operatorname{Aut}|$ labelings): $F_8$, the reflection of $F_8$ ($i \mapsto 17 - i$), and a second self-reflected structure (cherries along the spine $(3,16), (4,15), (5,10), (6,9), (8,11), (7,12), (2,13), (1,14)$; single leaves $0, 17$). Thus the family is not unique.

## 3. Tree Bridge, $\tau = 0$: Structural Lemmas (PROVED; No Density Used)

Hypothesis (throughout this section): $T'$ is a tree with all internal vertices of degree 3, its leaves labeled by distinct integers, and **S1-rigid ($\tau = 0$)**: for every pair of leaves $a \neq b$, $d(a, b) - 2 - |a - b| \not\equiv 0 \pmod 4$. Let $\chi$ be the 2-coloring of $T'$. **Phase:** $\pi(a) := \chi(a) + a \pmod 2$. The two phase classes are $A$ and $B$ (also viewed as label sets). If $X$ is one class, $\bar X$ is the other. "Extreme": the minimum or maximum label of its class. "Mixed cherry": a cherry whose two leaves lie in different classes (equivalently, odd label difference, since cherry leaves have the same $\chi$).

**Lemma 3.1 (F1).** For $a \neq b$ in the same class, $d(a, b) \equiv |a - b| \pmod 4$. (There is no condition for opposite-class pairs.)
*Proof.* $\pi(a) = \pi(b) \implies d(a, b) \equiv \chi(a) + \chi(b) \equiv a + b \pmod 2$; so $d(a, b) - 2 - |a - b|$ is even and $\not\equiv 0$, hence $\equiv 2$. For opposite classes this number is odd. $\square$

**Lemma 3.2 (F2).** For $a < b < c$ in the same class and $m = \operatorname{median}(a, b, c)$, $d(b, m)$ is even and $\ge 2$; moreover $d(a, m) \equiv b - a$ and $d(c, m) \equiv c - b \pmod 2$.
*Proof.* $2d(b, m) = d(a, b) + d(b, c) - d(a, c) \equiv (b - a) + (c - b) - (c - a) = 0 \pmod 4$. Since $b$ is a leaf and $m$ lies on the $a$–$c$ path, $m \neq b$. Also $2d(a, m) = d(a, b) + d(a, c) - d(b, c) \equiv 2(b - a) \pmod 4$; symmetrically for $c$. $\square$

**Lemma 3.3 (F3, private branch).** Let $X$ be a class, $j \in X$ non-extreme (in particular $|X| \ge 3$), and $w$ the neighbor of $j$. Of the two components of $T' - w$ other than $\{j\}$, one contains all of $X \setminus \{j\}$; the other, $Q(j)$, contains no $X$-leaf and at least one ($\bar X$-)leaf.
*Proof.* Let $i < j < k$ with $i, k \in X$. If $i$ and $k$ lay in different components, then $\operatorname{median}(i, j, k) = w$ and $d(j, w) = 1$ (odd), contradicting Lemma 3.2. Since there exist $X$-labels both smaller and larger than $j$, all of them lie in the same component. Every component contains a leaf of $T'$. $\square$

**Lemma 3.4 (F4).** If $j \neq j'$ are non-extreme leaves of the same class $X$, then $Q(j) \cap Q(j') = \emptyset$.
*Proof.* Let $w, w'$ be their neighbors. If $w = w'$, the components are $\{j\}, \{j'\}, Q$; since $Q(j)$ contains no $X$-leaf, $Q(j) = Q$ and $X \setminus \{j\} \subseteq \{j'\}$, so $|X| = 2$: contradiction. Thus $w \neq w'$. Since $j' \in X$, $j' \notin Q(j)$, so $w' \notin Q(j)$ (otherwise its neighbor $j'$ would also be in $Q(j)$); symmetrically $w \notin Q(j')$. If $v \in Q(j) \cap Q(j')$, the $v$–$w'$ path must pass through $w$ to leave $Q(j)$, yet since $v \in Q(j')$ all vertices of this path other than $w'$ lie in $Q(j')$, forcing $w \in Q(j')$: contradiction. $\square$

**Lemma 3.5 (F5).** If $j \in X$ is non-extreme and $Q(j)$ contains at least two leaves, then $|\bar X| \ge 2$ and $Q(j) \supseteq \{\min \bar X, \max \bar X\}$.
*Proof.* Let $q$ be the vertex of $Q(j)$ adjacent to $w$. Suppose $Q(j)$ contains a non-extreme leaf $y$ of $\bar X$; since $Q(j)$ is not a single leaf, $w_y := N(y) \in Q(j)$. The components of $T' - w_y$ other than $\{y\}$ are $U$ (containing $w$, hence $j \in X$) and $Z \subset Q(j)$ (whose leaves lie in $\bar X$, non-empty). Apply Lemma 3.3 to $y$ (in class $\bar X$): one of $U, Z$ has no $\bar X$-leaf; it is not $Z$, so $U$ has no $\bar X$-leaf and $\bar X \setminus \{y\} \subseteq Z$, hence $\bar X \subseteq Q(j)$. If no such $y$ exists, all leaves of $Q(j)$ are extremes of $\bar X$; there are at least two leaves, and $\bar X$ has exactly two extremes. In both cases the claim holds. $\square$

**Lemma 3.6 (mixed cherry count).** Let $c \ge 4$ ($c =$ number of leaves). In each class $X$, all non-extreme leaves except at most one lie in a mixed cherry. Consequently the number of mixed cherries satisfies $K \ge \max(|A|, |B|) - 3 \ge c/2 - 3$.
*Proof.* If $Q(j)$ is a single leaf $y$, then $y \in \bar X$ and $N(y) = w$, so $\{j, y\}$ is a mixed cherry. If two distinct $j, j'$ both had $Q(j)$ with at least two leaves, then by Lemma 3.5 both would contain $\min \bar X$, contradicting Lemma 3.4. Since $c \ge 4$, distinct $j$'s lie in distinct cherries. $\square$

**Lemma 3.7 (F6, same-class cherry).** If $\{i < j\} \subset X$ is a cherry, then $i = \min X$, $j = \max X$, and $j - i \equiv 2 \pmod 4$.
*Proof.* $d = 2 \equiv j - i$. If $k \in X$ satisfied $k < i$, the median of $k < i < j$ would be the common parent, giving $d(i, \text{median}) = 1$, contradicting Lemma 3.2; $k > j$ is symmetric. $\square$

*COMPUTED:* On all cubic trees with $c = 4..10$ leaves, all sparse S1-rigid labelings in $0..N$ ($N = 7..14$) were generated ($67{,}840$ instances total; $(c, N)$ breakdown in §11); (F1), (F3), (F4), (F5) [three forms: single leaf / extreme cherry of $\bar X$ / $|\bar X| = 3$], (F6), and the Lemma 3.6 bound hold in all of them.

## 4. Abstract Cherry System and Lemma K (PROVED; Finite Part COMPUTED)

**Definition.** (For an arbitrary bridge $B$.) A vertex $p \in V(B)$ is a **cherry vertex** if it is adjacent to two vertices $u_x, u_y$ of $C$. It is an **odd cherry vertex** if $|x - y|$ is odd. (When $c$ is even, $|x - y|$ and $c - |x - y|$ have the same parity, so this is independent of the choice of $e$; if $|V(B)| \ge 2$, a cherry vertex is a leaf of $B$.)

**Lemma 4.1 (necessary conditions).** Let $C$ be peripheral, $B = G - V(C)$ (any connected bridge), $p_1, \dots, p_K$ ($K \ge 2$) distinct odd cherry vertices, and assume (S1), (S2), (S3) hold with $\tau = 0$. Let $T_B$ be a spanning tree of $B$, $\chi$ its 2-coloring, and $\rho_{kl} = d_{T_B}(p_k, p_l)$. For each $k$, label its attachments so that $x_k \equiv \chi(p_k)$ and $y_k \equiv \chi(p_k) + 1 \pmod 2$. Then:
- **(C0)** $x_k - y_k$ is odd.
- **(C1)** For $k \neq l$: $|x_k - x_l| \equiv |y_k - y_l| \pmod 4$, and $\rho_{kl} \equiv \Delta_{kl} := |x_k - x_l| - 2 \pmod 4$.
- **(C2)** For $k \neq l$, $g_k = |x_k - y_k|$: if the cherry intervals are disjoint, $g_k + g_l \equiv 0$; if crossing ($\operatorname{lo}_a < \operatorname{lo}_b < \operatorname{hi}_a < \operatorname{hi}_b$), $-g_a - g_b + 2(\operatorname{hi}_a - \operatorname{lo}_b) \equiv 0 \pmod 4$.
- **(C3)** For distinct $k, l, m$, let $[a, b]$ be the ordered pair $(x_k, y_l)$, $D_1 = \Delta_{kl} - (b - a)$, $D_2 = -g_m$, and $[\operatorname{lo}_m, \operatorname{hi}_m]$ the interval of $m$: if $b < \operatorname{lo}_m$ or $\operatorname{hi}_m < a$, then $D_1 + D_2 \equiv 0$; if $a < \operatorname{lo}_m < b < \operatorname{hi}_m$, then $D_1 + D_2 + 2(b - \operatorname{lo}_m) \equiv 0$; if $\operatorname{lo}_m < a < \operatorname{hi}_m < b$, then $D_1 + D_2 + 2(\operatorname{hi}_m - a) \equiv 0 \pmod 4$.

*Proof.* The $p_k$ are leaves of $T_B$. $\rho_{kl} \equiv \chi(p_k) + \chi(p_l) \equiv x_k + x_l \equiv y_k + y_l \pmod 2$. Along the $T_B$-path $R_{kl}$, the ear $(x_k, x_l)$ has $D = \rho_{kl} - |x_k - x_l|$ even; by (S1) it is $\equiv 2$, so $\rho_{kl} \equiv |x_k - x_l| - 2$. The same for $(y_k, y_l)$ gives (C1). The cherry ears ($R = \{p_k\}$, $D = -g_k$, odd) are pairwise disjoint; their sum is even, and (S2)/(S3) require $\not\equiv 2$: (C2). The ear $(x_k, y_l)$ ($R = R_{kl}$, $D_1 = \rho_{kl} - |x_k - y_l| \equiv \Delta_{kl} - |x_k - y_l|$, odd) is disjoint from cherry $m$, because $p_m$ is a leaf of $T_B$ distinct from $p_k, p_l$ and cannot lie on $R_{kl}$; $D_1 + D_2$ is even: (C3). $\square$

In the tree model, $T_B = B$, odd cherry vertex $=$ mixed cherry, $x_k \in A$, $y_k \in B$ (or vice versa), and $\Delta_{kl} \equiv d(p_k, p_l)$.

**Proposition 4.2 (COMPUTED, independent programs; also an analytic Lean 4 proof in a dated addendum).** (C0)–(C3) depend only on the order type of the $2K$ labels and their residues mod 4 (every term is an absolute difference of two labels or twice a difference); every configuration can be compressed, preserving order and residues, into "canonical" positions with consecutive gaps in $1..4$. The numbers of canonical configurations (up to cherry relabeling) are: **$K = 1: 4$; $K = 2: 72$; $K = 3: 16$; $K = 4: 0$.**

*Two independent enumerations:* (i) incremental extension from $K - 1$ (inserting gaps of 8 between points of each valid configuration, trying all positions for the two endpoints of the new cherry, canonicalizing and deduplicating); (ii) direct brute force ($4^{2K-1}$ gap sequences $\times$ all matchings $\times$ orientations; conditions rewritten from the definition using virtual distances). Both (and a third program in the independent audit) gave $4, 72, 16, 0$.

**Corollary 4.3 (Lemma K; PROVED, computer-assisted).** If $C$ is an even peripheral cycle and $B = G - V(C)$ has at least $4$ odd cherry vertices, then using at most two disjoint ears from $C$ one obtains an even cycle of length $\equiv c + 2 \pmod 4$. In particular, if four edges of $C - e$ are bases of four triangles whose apices lie in $B$, then cycles of lengths $\equiv 0$ and $\equiv 2 \pmod 4$ pass through $e$.
*Proof.* If no witness exists, (S1)–(S3) hold with $\tau = 0$; Lemma 4.1 gives (C0)–(C3) on four cherries; Proposition 4.2: impossible. $\square$

*Checks:* For all $728$ two-ear-rigid instances found in the sparse model ($120 + 56 + 424 + 128$; $K = 0..3$), the mixed cherries satisfy (C0)–(C3) (no false rejections); $K = 3$ genuinely occurs ($c = 6$ star tree), and $K = 4$ never occurs. Real-instance check: in the S1-rigid trees $F_8, F_{12}, F_{16}$ (§2) with $m$ mixed cherries, for every 4-cherry subfamily ($70 + 495 + 1{,}820 = 2{,}385$ subfamilies), a two-ear cycle of length $\equiv c + 2 \pmod 4$ using only the ear pairs of Lemma 4.1 was explicitly constructed and found in every single one.

## 5. Theorem A

**Theorem A (PROVED; computer-assisted).** Let $G$ be a 3-connected cubic graph, $e \in E(G)$, $C$ an even peripheral cycle through $e$, and $G - V(C)$ a tree. Then using at most two disjoint ears from $C$ (single ear, serial pair, or crossing pair), there exists an even cycle through $e$ of length $\equiv c + 2 \pmod 4$. In particular, cycles of both $0$ and $2 \pmod 4$ lengths pass through $e$ ($K1 \wedge K2$ holds at $e$).

*Proof.* $c \ge 4$. Suppose no witness exists: in the tree model, (S1)–(S3) hold with $\tau = 0$; in particular the labeling is S1-rigid. By Lemma 3.6, the number of mixed cherries is $K \ge c/2 - 3$. The parents of mixed cherries are odd cherry vertices; by Lemma 4.1 and Proposition 4.2, $K \le 3$. Hence $c \le 12$. Exhaustive search (§11, two independent methods; extended to $c \le 24$ in the independent audit): for even $c \le 12$, the only S1-rigid labelings are the $32$ labelings at $c = 10$ (a single orbit), and in all $32$ a cycle of length $12$ is explicitly constructed using two serial ears (§2; (S2) fails). Contradiction. $\square$

*Notes.* (1) The proof uses evenness of $c$ only to say "$\tau = 0$ is the relevant residue"; the combinatorial statement (for every $c \ge 4$, there is a single ear with $D \equiv 0$, or a serial pair with $D_1 + D_2 \equiv 2$, or a crossing pair with $\dots \equiv 2$) also holds for odd $c$, though there it has no bearing on $K1 \wedge K2$. (2) Because the structural lemma and abstract system do not use density, the result also holds for sparse labelings with $c \ge 13$; sparse two-ear-rigid configurations exist at small $c$ ($c = 4, 6, 7$). (3) The theorem does not yield "exact difference 2"; the witness is mod 4.

**Corollary 5.1.** If $e$ is an edge of an even peripheral cycle whose bridge is a tree, then $K1 \wedge K2$ holds at $e$. (Such graphs have $n = 2c - 2$, "tree $+$ cycle through its leaves.")

**Corollary 5.2 (single ear; COMPUTED).** For an even $C$ with a tree bridge, a single ear with $D \equiv 0$ is absent in $c \le 24$ only at $c = 10$ (one orbit) and $c = 18$ (three orbits); by Proposition 2.1, examples without one exist for every $c \equiv 2 \pmod 8$, $c \ge 10$. Two ears suffice in all of them (Theorem A).

## 6. Additional Structure for Single-Ear Classification (PROVED Lemmas; Classification Itself Is [GAP-3])

The §3 hypothesis (S1-rigid, $\tau = 0$) remains in force.

**Lemma 6.1 (R1).** Let $j \in X$ be non-extreme, and let $J(j)$ be the vertex closest to $j$ that is the median of $j$ and two other $X$-leaves. Then $d(j, J(j))$ is even.
*Proof.* The side branches at internal vertices of the $j$–$J(j)$ path contain no $X$-leaves (otherwise a closer median would exist); the other two branches $W_1, W_2$ at $J(j)$ each contain an $X$-leaf, and $X \setminus \{j\} \subseteq W_1 \cup W_2$. Let $m = \min X, M = \max X$. If $m, M$ lie in different branches, take $(m, j, M)$; if in the same branch (say $W_1$), take $a' \in W_2 \cap X$: if $a' > j$ take $(m, j, a')$, and if $a' < j$ take $(a', j, M)$. In each triple $j$ is the middle label and the median vertex is $J(j)$; apply Lemma 3.2. $\square$

**Lemma 6.2 (R2).** Assume $|A|, |B| \ge 4$ (by Lemmas 3.3–3.4, $||A| - |B|| \le 2$, so $c \ge 10$ suffices). For any non-extreme $j \in X$, all leaves in side branches attached to internal vertices of the $j$–$J(j)$ path other than $N(j)$ and $J(j)$ are extremes of $\bar X$. Consequently, in each class at most one non-extreme leaf has $d(j, J(j)) \ge 4$, and for it $d = 4$; for all others $d(j, J(j)) = 2$.
*Proof.* Let $Y$ be a side branch at an internal vertex $v$; $Y$ contains no $X$-leaf. Suppose $y \in Y$ is non-extreme in $\bar X$; apply Lemma 3.3 to $y$. If $Y = \{y\}$, then $N(y) = v$; the $j$-side branch at $v$ contains $Q(j)$ (an $\bar X$-leaf), so the branch free of $\bar X$-leaves is the $J(j)$-side, which contains at least two $X$-leaves; by the dichotomy in the proof of Lemma 3.5, either its leaves are exactly $\{\min X, \max X\}$ or $X \subseteq$ that branch; since $j$ is not there, $X = \{j, \min X, \max X\}$, so $|X| = 3$: contradiction. If $Y$ has at least two leaves, then $N(y) \in Y$, and both branches of $N(y)$ other than $\{y\}$ contain an $\bar X$-leaf (one is the rest of $Y$, the other contains $Q(j)$): contradiction to Lemma 3.3. Side branches of distinct $(j, \text{internal vertex})$ pairs are disjoint (below $J(j)$ there is a unique $X$-leaf, so two "lower" components cannot intersect), and each contains at least one of the two extremes of $\bar X$: at most 2 side branches in total; the number of internal vertices $d(j, J(j)) - 2$ is even. $\square$

**Lemma 6.3 (ends).** (i) If two mixed cherries $\{i, y\}, \{i', y'\}$ ($i, i' \in A$) attach to the same vertex $z$, then $i \equiv i'$ and $y \equiv y' \pmod 4$, and every $A$-label between $i$ and $i'$ has the same parity as $i$. (ii) A mixed cherry and a same-class cherry cannot both attach to the same vertex $z$.
*Proof.* (i) $d(i, i') = 4$ and Lemma 3.1; for $a \in A$ with $i < a < i'$, $d(a, i) = d(a, i') \implies a - i \equiv i' - a \pmod 4$. (ii) For a cherry $\{u, v\} \subset X$ and the $X$-leaf $i$ of a mixed cherry, $|i - u| \equiv |i - v| \equiv 0$, whereas $|u - v| \equiv 2 \pmod 4$. $\square$

*COMPUTED:* R1 holds in $234{,}560$ tests, R2 in $7{,}200$ side branches (across $108{,}560$ classes with $|A|, |B| \ge 4$), and the double mixed-cherry lemma in $54{,}048$ tests.

The full classification remains open: **[GAP-3]**. What is known: for $c \le 24$, S1-rigid labelings exist only at $c = 3$ ($K_4$), $c = 10$ ($1$ orbit), and $c = 18$ ($3$ orbits; $2$ up to reflection); Proposition 2.1 gives at least one for every $c \equiv 2 \pmod 8$; all found examples have the form "one single leaf at each end, one mixed cherry at each spine vertex" (consistent with the lemmas of §3, §6: every non-extreme leaf lies in a mixed cherry). Conjecture (weak basis): an S1-rigid tree labeling exists only when $c = 3$ or $c \equiv 2 \pmod 8$. Thanks to Theorem A, this classification is not needed for $K1 \wedge K2$.

## 7. Odd $C$ ($\tau$ Odd), Tree Bridge: Structural Results and [GAP-2] Closure

$T'$ cubic tree, leaves $0..L$ (dense), $c$ odd ($L$ even), $\tau \in \{1, 3\}$, phase classes $A, B$.

**Lemma 7.1 (counting; PROVED).** Set $\alpha := (\#\text{even labels in } A) - (\#\text{odd labels in } A)$, and $\beta$ analogously for $B$. In every labeled cubic tree, $\alpha - \beta \equiv 0 \pmod 3$ and $\alpha + \beta = [c \text{ odd}]$. When $c$ is odd, $\alpha \equiv \beta \equiv 2 \pmod 3$; in particular, neither class is empty.
*Proof.* The $\chi = 0$ leaves are the evens of $A$ and the odds of $B$; $\chi = 1$ are the odds of $A$ and the evens of $B$. Count edges from the two color classes: $c_0 + 3n_0 = c_1 + 3n_1 \implies \alpha - \beta = c_0 - c_1 \equiv 0 \pmod 3$. $\square$

**Lemma 7.2 (expansion of $\text{Rigid}_2(\tau \text{ odd})$; PROVED).** (O1) For $a, b$ in different classes, $d(a, b) \equiv |a - b| + \tau \pmod 4$. (O2) For $\{x < y\}$ in the same class and $\{u < v\}$ in different classes with disjoint $T'$-paths: serial $\implies d(x, y) \equiv y - x$; crossing $u < x < v < y \implies d(x, y) \equiv y - x + 2(v - x)$; $x < u < y < v \implies d(x, y) \equiv y - x + 2(y - u)$; nested: no condition. (Two same-class or two opposite-class ears impose no mutual condition.)
*Proof.* Opposite classes: $D$ is odd, so (S1) gives $D \equiv \tau + 2$. Same class: $D$ is even. The sum in (S2)/(S3) has the parity of $\tau + 2$ only when one ear is odd and one is even; $D_{\text{even}} \not\equiv 0$, i.e., $\equiv 2$ (serial) or $D_{\text{even}} + 2(j_1 - i_2) \equiv 2$ (crossing). $\square$

**Proposition 7.3 (COMPUTED).** The abstract mixed-cherry system for odd $\tau$ ((M0) $g \equiv 2 - \tau$; (M1) $|a_k - b_l| \equiv |b_k - a_l|$, $\Delta_{kl} \equiv |a_k - b_l| + \tau - 2$; (M2) same-class inter-cherry ear with a third cherry) yields $2, 28, 8, \mathbf{0}$ valid configurations for $K = 1, 2, 3, 4$ (for $\tau = 1$ and $\tau = 3$ separately). Hence in $\text{Rigid}_2(\tau \text{ odd})$, the number of mixed cherries is $\le 3$.

**Lemma 7.4 (same-class cherry; PROVED, by hand).** Under $\text{Rigid}_2(\tau \text{ odd})$, dense labeling, with both classes non-empty, let $S = \{x < y\} \subset X$ be a same-class cherry, $g = y - x$. Then it is one of three types: (S2) $\{0, L\}$, $L \equiv 2 \pmod 4$, $\bar X \subseteq \text{odd labels}$; (S0a) $\{0, L\}$, $L \equiv 0 \pmod 4$, $\bar X \subseteq \text{even labels}$; (S0b) $g \equiv 0 \pmod 4$, $X = \{x, y\} \cup \{x + \text{odd}, < y\}$, $\bar X =$ everything else. Corollary: there is at most one same-class cherry.
*Proof.* By (O1) and $d(a, x) = d(a, y)$: every $a \in \bar X$ outside $[x, y]$ gives $g \equiv 0$, and every $a \in \bar X$ inside gives $g \equiv 2(a - x) \pmod 4$. By (O2) with an opposite-class pair $(u < v)$ disjoint from $S$: serial $\implies g \equiv 2$; $u < x < v < y \implies v - x \equiv 1 + g/2$; $x < u < y < v \implies y - u \equiv 1 + g/2 \pmod 2$. If $g \equiv 2$: $\bar X \subset (x, y)$, $a - x$ odd; if $x > 0$, the crossing pair $(0, a)$ requires $v - x$ even: contradiction; $y < L$ symmetric: type (S2). If $g \equiv 0$: $[0, x - 1]$ and $[y + 1, L]$ are monochromatic; the interior even-shifted labels $E$ ($x + 2 \in E$) lie in the same class as every exterior label; interior elements of $\bar X$ lie in $E$. If the exterior is non-empty, the common class cannot be $X$ (would force $\bar X = \emptyset$): (S0b); if empty: (S0a). Uniqueness: pairs of types for two distinct cherries contradict the shape of the class sets (in (S0b), $X$ contains both $x$ and $x + 1$, while $\bar X$ has a gap of 3). $\square$

**Corollary 7.5.** In any $\text{Rigid}_2(\tau \text{ odd})$ labeling, $T'$ has at most $4$ cherries ($\le 3$ mixed, $\le 1$ same-class): the bridge tree $T$ has at most $4$ leaves (a path, a spider with three legs, or an $H$-tree; single leaves along its branches).

**Lemma 7.6 (PROVED, by hand).** For odd $c \ge 7$, in $\text{Rigid}_2(\tau)$ we have $|A| \ge 2$ and $|B| \ge 2$.
*Proof.* Suppose $A = \{a\}$. Every cherry not containing $a$ is a same-class cherry in $B$; in Lemma 7.4, (S0b) requires $|\bar X| \ge 2$, so every such cherry is $\{0, L\}$. There are at least two cherries and $a$ lies in at most one: $T'$ is a caterpillar with end cherries $\{a, b_1\}$ and $\{0, L\}$; spine $s_1 \dots s_m$ ($m = c - 2$), single leaves $\ell_t$ ($2 \le t \le m - 1$). By (O1): $|a - \ell_t| \equiv t + 1 - \tau$ and $a \equiv L - a \equiv m + 1 - \tau$. Suppose $r < t$ and $\ell_r, \ell_t > a$; consider the ear $E = (a, \ell_r)$ (path $s_1 \dots s_r$). If $\ell_t < \ell_r$, then $F = (0, \ell_t)$ (path $s_t \dots s_m$) is disjoint from and crosses $E$: we need $D_F + 2(\ell_t - a) \equiv 2$, yet $D_F + 2(\ell_t - a) = m - t + (\ell_t - a) - a \equiv 0$. If $\ell_r < \ell_t$, then $F' = (\ell_t, L)$ is disjoint from and serial with $E$: we need $D_{F'} \equiv 2$, yet $D_{F'} = m - t - (L - a) + (\ell_t - a) \equiv 0$. Hence at most one single leaf has label $> a$; by reflection ($i \mapsto L - i$, preserving rigidity), at most one has label $< a$. Thus $m - 2 \le 2$, so $c \le 6$. $\square$

**Lemma 7.7 (median parity; PROVED).** Let $\{x < y\} \subset X$ be same-class, $z \in \bar X$, $\mu = \operatorname{median}(z, x, y)$, and assume $\{x, y\}$ is serially active (there exists an opposite-class pair whose $T'$-path is disjoint from the $\{x, y\}$ path and whose label interval is disjoint from $[x, y]$). Then: $z < x < y \implies d(\mu, x)$ even; $x < y < z \implies d(\mu, y)$ even; $x < z < y \implies d(z, \mu)$ odd.
*Proof.* By (O2): $d(x, y) \equiv y - x$. By (O1): $d(x, y) = d(z, x) + d(z, y) - 2d(z, \mu) \equiv |z - x| + |z - y| + 2 - 2d(z, \mu) \pmod 4$. For $z < x < y$: $2(x - z) + 2 \equiv 2d(z, \mu)$, so $d(z, \mu) \equiv x - z + 1 \equiv d(z, x) \pmod 2$. For $x < z < y$: $2 \equiv 2d(z, \mu)$. $\square$

*Note (full closure of [GAP-2]):* The independent computer-assisted proof and audit of [GAP-2] are in `proof-odd-c-tree-bridge.md` and `audit-odd-c-tree-bridge.md`. In addition, a dated addendum (December 24–25, 2026) reports an elimination of all five macro tree topologies ($(0,2,0)$ caterpillar, $(0,1,1)$ path, $(1,3,0)$ and $(1,2,1)$ three-legged spiders, and $(2,3,1)$ $H$-tree) for all odd $c \ge 5$, $\tau \in \{1, 3\}$ without relying on a finite-$c$ search cutoff, accompanied by a Lean 4 formal verification (zero Mathlib dependencies, standard axioms); that dated addendum has not yet undergone a separate independent human/peer audit.

## 8. When the Bridge Contains a Cycle: Observations and a Small Proved Case ([GAP-1])

**COMPUTED.** In the exhaustive enumeration for $n \le 20$, in every $(C, e)$ pair lacking a single-ear witness the bridge is a **tree**. Counts: $n = 4: 12$ ($K_4$), $8: 2$, $12: 18$, $16: 25$, $20: 978$ [all odd $C$, $c = 3, 5, 7, 9, 11$]; $n = 18: 1$ [even $C$, $c = 10$]; $n = 6, 10, 14: 0$. Unwitnessed pairs whose bridge contains a cycle: $0$ (out of $8{,}324{,}797$ $(C, e)$ pairs for $n \le 18$; at $n = 20$, all $72{,}272{,}736$ even $C$ have a single-ear witness, $978$ of $76{,}879{,}699$ odd $C$ lack a single-ear witness, and $0$ lack a two-ear witness).

**Warning (COMPUTED).** The statement "$0 \in D$ set" is not independent of the parity of $c$: when $c$ is odd and the bridge has a cycle, there exist pairs with no $D \equiv 0$ ear ($n = 8: 2$ [$c = 3$]; $n = 10: 76$ [$c = 5$, Petersen type, $\mu(B) = 1$]; $n = 14: 4$ and $n = 18: 4$ [$c = 5$]). For even $c$, "missing $D \equiv 1$ or $3$" is routine (bipartite graphs). Thus any proof of [GAP-1] must use parity or $c \ge 6$.

**COMPUTED: bridge-first search (beyond the $n \le 20$ enumeration).** Given $B$ (connected, max degree 3), labels $0..c-1$ are distributed across the $3 - \deg(v)$ attachment slots of each $v$ ($c = 3|B| - 2|E(B)|$, $n = |B| + c$); all S1-rigid($\tau$) labelings are found by backtracking; 3-connectivity of $G$ is filtered separately (the filter is essential: non-3-connected $G$ do admit rigid examples with cyclic bridges, e.g., $n = 12, c = 4$; $n = 22, c = 10$). $\mu = |E(B)| - |B| + 1$.

| $\mu$ | $\tau = 0$: S1-rigid $(B, \text{labeling})$ with 3-connected $G$ | Scope |
|---|---|---|
| $1$ ($n = 2c$) | $c = 5$: exists ($3$ bridges; Petersen type); $c = 4$ and $c = 6..18$: NONE | all unicyclic $B$, $c \le 18$ ($25{,}788$ bridges at $c = 16$) |
| $2$ ($n = 2c + 2$) | $c = 4..12$: NONE | all bicyclic $B$, $|B| \le 14$ |
| $3$ ($n = 2c + 4$) | $c = 5$: exists ($1$ bridge; $n = 14$); $c = 4, 6, 7, 8, 9$: NONE | $|B| \le 13$ |
| $4, 5$ | $c = 4..7$ ($\mu = 4$), $c = 4$ ($\mu = 5$): NONE | $|B| \le 13, 12$ |

Odd $\tau$ (odd $c$; "no $D \equiv \tau$ ear"): for $\mu = 1$, no rigid labelings exist at $c = 5, 7, 9, 11, 13$. For $\mu = 2$ ($c = 5, 7, 9, 11$), $\mu = 3$ ($c = 5, 7, 9$), $\mu = 4$ ($c = 5$), rigid labelings exist, but none yields a 3-connected $G$.

**Proposition 8.1 (PROVED).** If $B$ is a single cycle (each vertex having one attachment; $n = 2c$) and $c$ is even, then a single ear with $D \equiv 0$ exists.
*Proof.* Let $\theta(i)$ be the position of $b_i$ on $B$ (mod $c$), $\delta = (\theta(j) - \theta(i)) \bmod c$; the two ears for $(i, j)$ have $D = \delta - (j - i)$ and $c - \delta - (j - i)$. Suppose no witness exists. If $c \equiv 0 \pmod 4$: for odd $j - i$, $\delta \notin \{\pm(j - i)\}$, so $\delta$ is even; thus $\theta(i) \equiv \theta(j) \pmod 2$ for all opposite-parity $i, j$, forcing all $\theta$'s to have the same parity: contradicts bijectivity of $\theta$. If $c \equiv 2 \pmod 4$: for even $j - i$, $\delta \notin \{0, 2\}$, so $\delta$ is odd; the indices $0, 2, 4$ require pairwise distinct parities of $\theta$: contradiction ($c \ge 6$). $\square$ (At $c = 5$, the pentagram arrangement—Petersen—is a genuine exception: odd $c$.)

**Observation 8.2 (DRAFT-PROOF; untested).** If $B$ is bipartite and S1-rigid ($\tau = 0$), then the phases $\pi(i) = \chi(b_i) + i$ are well-defined; for same-phase $i < j$, all $b_i$–$b_j$ paths have length $\equiv j - i + 2 \pmod 4$; for every non-extreme $j$ whose $b_j$ has a single attachment, there is a single vertex $v_j$ separating the two neighbors of $b_j$ in $B - b_j$ from all other attachment vertices of the same phase (applying Lemma 3.3 across spanning trees $+$ Menger). This generalizes the "private branch" to bridges with cycles (for the full bipartite proof, see `proof-bipartite-bridge-with-cycle-and-theorem-3.md`).

## 9. Edges Whose Peripheral Cycles Are All Odd, and Exact Difference 2 (PE2★)

**Edges with only odd peripheral cycles and the $TL_c$ family.** Number of edges with no even peripheral cycle: $n = 8: 11$; $10: 23$; $12: 147$; $14: 574$; $16: 4{,}829$; $18: 34{,}481$. For all except three examples, some odd peripheral cycle has a single-ear witness ($D \ni 1$ and $3$). Edges having no peripheral cycle with a single-ear witness: the $6$ edges of $K_4$, and one edge each at $n = 8, 12, 16, 20$ (none at $n = 18$).

**Analysis (COMPUTED + by hand).** All examples belong to a single family: **$TL_c$** ($c$ odd), the "triangle-capped ladder": vertices $u_0 \dots u_{c-1}, b_1 \dots b_{c-2}$; edges $u_i u_{i+1}$, $e = u_0 u_{c-1}$, $b_t b_{t+1}$, $u_0 b_1, u_1 b_1$, $u_i b_i$ ($2 \le i \le c - 3$), $u_{c-2} b_{c-2}, u_{c-1} b_{c-2}$; $n = 2c - 2$. $TL_3 = K_4$, $TL_5 \cong \text{GCZJd\_}$, $TL_7 \cong \text{K?ABEDoM?wP\_}$, $TL_9 \cong \text{O???C@\_oKaL?DOI\_@o?k?}$. Exactly two peripheral cycles pass through $e$, in both the bridge is a path-tree, and the $D$ set is exactly $\{-2, -1, 0\}$. The only single-ear even length is $c + 1$. Two ears: the cherry $(0, 1)$ [$D = -1$] and the rung ear $(2, 3)$ [$D = 0$] are serial and disjoint, giving length $c + 3$. Hence in $TL_c$ ($c \ge 5$), cycles of lengths $c + 1$ and $c + 3$ pass through $e$ (exact difference 2).

**What is needed for EXACT difference 2 (COMPUTED, $n \le 18$ EXHAUSTIVE).** Let $S_1 / S_2 :=$ the set of even cycle lengths obtainable from $C$ with at most $1 / 2$ disjoint ears (including $c$ if $C$ is even); "exact-2": the set contains both $\ell$ and $\ell + 2$.

| $n$ | $(C, e)$ even $C$ | $S_1$ exact-2 | $D = 0$ EXACT | $(C, e)$ odd $C$ | $S_1$ exact-2 | $S_2$ exact-2 (even $+$ odd) |
|---|---|---|---|---|---|---|
| 6 | 48 | 48 | 48 | 6 | 6 | all |
| 8 | 60 | 60 | 60 | 89 | 87 | all |
| 10 | 540 | 540 | 536 | 307 | 307 | all |
| 12 | 2,188 | 2,188 | 2,104 | 2,654 | 2,636 | all |
| 14 | 23,346 | 23,346 | 22,520 | 18,415 | 18,415 | all |
| 16 | 233,580 | 233,580 | 224,628 | 261,614 | 261,573 | all |
| 18 | 4,066,100 | 4,066,099 | 3,952,780 | 3,715,838 | 3,715,838 | all |

Edge level (first applicable type): $T1E =$ exact $D = 0$ single ear on an even peripheral $C$; $T1 =$ exact-2 in $S_1$ of some peripheral $C$ (excluding $T1E$); $T2 =$ requires two ears.

| $n$ | $T1E$ | $T1$ | $T2$ | none |
|---|---|---|---|---|
| 8 | 37 | 10 | 1 | 0 |
| 10 | 183 | 27 | 0 | 0 |
| 12 | 826 | 199 | 1 | 0 |
| 14 | 6,322 | 839 | 0 | 0 |
| 16 | 60,538 | 7,333 | 1 | 0 |
| 18 | 768,179 | 54,457 | 0 | 0 |

Reading: (i) For $K1^\star$, exact equality "$D(R) = 0$" works on $77\%$–$93\%$ of edges but is not necessary. (ii) For odd $C$, pairs with a mod 4 single-ear witness but no exact-2 single-ear witness occur only at $n = 16$ ($16$ pairs). (iii) Two ears are forced only at $TL_c$ edges. (iv) **(PE2★):** For every $G \neq K_4$, edge $e$, and peripheral cycle $C$ through $e$, $S_2$ contains an exact-2 pair (all $8{,}324{,}785$ pairs for $n = 6..18$). No proof exists (**[GAP-4]**).

## 10. Open Steps

- **[GAP-1] (PE-cyclic):** If $C$ is peripheral and $B = G - V(C)$ contains a cycle, a single-ear witness exists (even $c$: $D \equiv 0$; odd $c$: $D \equiv 1$ and $D \equiv 3$). The bipartite $B$ and $\mu = 1$ cases are closed in `proof-bipartite-bridge-with-cycle-and-theorem-3.md` and `proof-odd-c-bridge-with-cycle.md`; general non-bipartite cyclic bridges remain open.
- **[GAP-2]:** $C$ odd, tree bridge $\implies$ both even residues with at most two ears. Closed (see `proof-odd-c-tree-bridge.md` and the dated addendum in §7).
- **[GAP-3]:** Full classification of S1-rigid ($\tau = 0$) cubic tree labelings ($c \le 24$ COMPUTED: only $c = 3, 10, 18$; $F_m$ exists for every $c \equiv 2 \pmod 8$; full classification open).
- **[GAP-4] (PE2★):** Proof for exact difference 2 instead of mod 4 remains open.

## 11. Summary of Computational Checks

- **All 3-connected cubic graphs $n = 4..18$ (`geng`):** all $(e, \text{peripheral } C)$ pairs ($n = 18$: $30{,}468$ graphs, $822{,}636$ edges, $7{,}781{,}938$ pairs); exact agreement between two independent programs.
- **Cubic trees ($c = 3..18$, S1-rigid $\tau = 0$):** $c = 3: 6$, $c = 10: 32$, $c = 18: 1{,}536$ ($3$ orbits); all other $c$: $0$. ($c \le 12$ by two independent methods; extended to $c \le 24$ in the independent audit.)
- **Abstract cherry system ($\tau = 0$):** $K = 1..4 \mapsto 4, 72, 16, 0$ by two independent programs. ($\tau = 1, 3$: $2, 28, 8, 0$.)
- **Sparse S1-rigid labelings:** $(c, N) = (4,7), (5,8), (6,9), (6,11), (7,10), (7,13), (8,10), (8,14), (9,12), (10,12)$ — (F1)–(F6), Lemma 3.6, and (C0)–(C3) verified across $67{,}840$ instances; R1, R2, and the ends lemma verified across $58{,}008$ instances.
- **Dense $\text{Rigid}_2$ (direct definition):** $\tau = 0$, $c = 4..14$: $0$; odd $\tau$ and odd $c$, $c = 5..9$: $0$.
- **Checks of Lemmas 7.4 and 7.6:** for $\tau = 1, 3$, $c = 5..11$, $1{,}096$ and $400$ labelings ($3{,}288$ pairs) verified respectively.
- **Bridge-first search:** table in §8; with 3-connectivity filter.

Untested: Observation 8.2 (because no cyclic, bipartite, S1-rigid example was found).

## 12. Core Tools Transferred to Other Parts

1. **Abstract local system method:** For ear families whose disjointness is independent of tree shape, rigidity conditions depend only on order type and mod 4 residues; finite enumeration yields an upper bound ($K \le 3$ for $\tau = 0$ and odd $\tau$).
2. **Lemma K** (Corollary 4.3): even $C$, any bridge, four odd cherry vertices $\implies$ two-ear witness.
3. **Structural lemmas** (§3, §6): phase classes, private branch, $K \ge c/2 - 3$, regularity (R1, R2), and ends in S1-rigid tree bridges.
4. **Counting Lemma 7.1:** for odd $c$, neither phase class is empty, $\alpha \equiv \beta \equiv 2 \pmod 3$.
5. **$F_m$ and $TL_c$ families:** explicit witnesses that a single ear fails infinitely often for both even $C$ and odd $C$.

## 13. Dated Addendum (December 25, 2026): Statement (Q) and Lemma Q-Parity

*Note: This section was added after the main Theorem A audit (`audit-even-c-tree-bridge.md`).*

**Lemma Q-Parity (PROVED; $n \le 20$ COMPUTED: $0$ violations across $3{,}605{,}694$ triples $(G, e, C)$ in $429{,}864$ 3-connected cubic graphs).**
Let $G \neq K_4$ be a 3-connected simple cubic graph, $e = xy \in E(G)$ an edge lying in no triangle, and $C = x x_1 a x_2 x \subseteq G - y$ a $4$-cycle. Then $F := G - V(C)$ is connected, $S := (N_G(x_1) \cup N_G(x_2)) \cap V(F)$ is non-empty, and there exists a **simple path of odd length** in $F$ from $y$ to some $z \in S$.

**Corollary (Statement (Q); PROVED).**
If $G \neq K_4$ is 3-connected cubic, $e = xy$ lies in no triangle, and $x$ lies in a $4$-cycle not containing $e$, then $K1^\star(e)$ holds: there exist two even cycles through $e$ whose lengths differ by exactly $2$.

*Proof.*
1. **$C$ is induced and $F = G - V(C)$ is connected ($|\delta_G(V(C))| = 4$).**
   Since $G \neq K_4$ is simple and cubic, $|V(G)| \ge 6$ and $|V(F)| \ge 2$. Because $N_G(x) = \{y, x_1, x_2\}$ and $a \neq y$, we have $xa \notin E(G)$. If $x_1 x_2 \in E(G)$, then $N_G(x_1) = \{x, a, x_2\}$ and $N_G(x_2) = \{x, a, x_1\}$, leaving at most $2$ edges leaving $V(C)$ ($xy$ and the third edge of $a$); since $|V(F)| \ge 2$, this yields a 2-edge cut, contradicting 3-connectivity. Hence $C$ is induced and each of $x, x_1, x_2, a$ has exactly one edge to $G - V(C)$: $|\delta_G(V(C))| = 4$. Let the endpoints of these four edges in $G - V(C)$ be $y, z_1, z_2, b$ respectively (since $e = xy$ is in no triangle, $y \notin \{z_1, z_2\}$; possibly $z_1 = z_2$ or $b \in \{y, z_1, z_2\}$). By 3-edge-connectivity of $G$, every connected component of $G - V(C)$ sends at least $3$ edges to $V(C)$; since the total is $4 < 6$, $G - V(C)$ has a single component: $F = G - V(C)$ is connected and $S = \{z_1, z_2\} \subseteq V(F)$ is non-empty.
2. **Contradiction hypothesis and block-cut tree reduction ($F$ is bipartite).**
   Suppose for contradiction that $F$ contains no simple path of odd length from $y$ to any $z \in S$. In the block-cut tree $\mathcal{T}(F)$ of $F$, let $U \subseteq V(F)$ be the union of the vertex sets of all blocks contained in the minimal subtree connecting $y$ and the vertices of $S$.
   - *Every block $B \subseteq U$ is bipartite:* let $B$ be a block along a simple path from $y$ to some $z \in S$, entering and leaving $B$ at $u \neq v \in V(B)$. If $B$ were non-bipartite ($|V(B)| \ge 3$, 2-connected, containing an odd cycle $Q$), Menger's theorem gives two vertex-disjoint paths from $\{u, v\}$ to $V(Q)$; truncating each at its first intersection with $V(Q)$ yields two vertex-disjoint paths $R_1 (u \leadsto p)$ and $R_2 (v \leadsto q)$ internally disjoint from $V(Q)$ ($V(R_1) \cap V(Q) = \{p\}$, $V(R_2) \cap V(Q) = \{q\}$, $p \neq q$). Since the two $(p, q)$-arcs of $Q$ have opposite parities, the concatenations $R_1 \cdot \text{arc} \cdot R_2^{-1}$ produce both an even and an odd simple $(u, v)$-path in $B$. Replacing the $B$-segment of the path with the appropriate one yields an odd simple $(y, z)$-path in $F$: contradiction.
   - Since every cycle in a graph lies in a single block, all blocks in $U$ being bipartite implies $F[U]$ has no odd cycle and is therefore bipartite. Let $(A, B)$ be the 2-coloring of $F[U]$ with $y \in A$; since $F[U]$ is connected and has no odd $(y, z)$-path, $S = \{z_1, z_2\} \subseteq A$.
   - *$U = V(F)$:* if $F - U$ were non-empty, any component $K$ of $F - U$ would by the structure of $\mathcal{T}(F)$ attach to $U$ through a single cut-vertex $v^* \in U$. Since $y, z_1, z_2 \in U$, none of $x, x_1, x_2$ has an edge to $K$; the only vertex of $V(C)$ that can be adjacent to $K$ is $a$. Thus $N_G(K) \subseteq \{v^*, a\}$, giving a separating set of size at most $2$ (with $x \notin K \cup \{v^*, a\}$ and $K \neq \emptyset$): contradicts 3-connectivity of $G$. Hence $U = V(F)$, so all of $F$ is bipartite with $y, z_1, z_2 \in A$.
3. **Contradiction by mod-3 deficiency counting.**
   For the 2-coloring $(A, B)$ of $F$, let $d_A := |E_G(A, V(C))| = \sum_{v \in A}(3 - \deg_F(v))$ and $d_B := |E_G(B, V(C))| = \sum_{v \in B}(3 - \deg_F(v))$. Then $3|A| - d_A = |E(F)| = 3|B| - d_B \implies d_A \equiv d_B \pmod 3$. On the other hand, $d_A + d_B = |\delta_G(V(C))| = 4$, and since the $V(C)$-endpoints of $xy, x_1 z_1, x_2 z_2$ are distinct, these three distinct edges go to $A$, so $d_A \ge 3$. Thus $(d_A, d_B) \in \{(4, 0), (3, 1)\}$; neither $4 \equiv 0 \pmod 3$ nor $3 \equiv 1 \pmod 3$ holds. Contradiction.
4. **Deduction of (Q).**
   In the hypothesis of (Q), a $4$-cycle $C$ through $x$ avoiding $e = xy$ must contain $x_1, x_2$ (since $N_G(x) = \{y, x_1, x_2\}$); if its fourth vertex were $a = y$, the triangle $xx_1y$ would contain $e$, so $C \subseteq G - y$ holds and Lemma Q-Parity applies directly. Taking the odd simple $(y, z)$-path $P \subseteq F$ given by Lemma Q-Parity (say $z = z_1 \in N_G(x_1)$),
   $$Z_1 := x x_1 z_1 P y x \quad (|Z_1| = |P| + 3), \qquad Z_2 := x x_2 a x_1 z_1 P y x \quad (|Z_2| = |P| + 5)$$
   are two simple cycles through $e = xy$ of even lengths differing by exactly $2$. $\square$
