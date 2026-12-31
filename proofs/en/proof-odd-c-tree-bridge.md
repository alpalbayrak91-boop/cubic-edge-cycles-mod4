# Odd Peripheral Cycle and Tree Bridge (Theorem C / GAP-2)

**Verdict:** If $c \ge 5$ is odd and the bridge $B = G - V(C)$ is a tree, then using at most two disjoint ears from $C$ there exist cycles through $e$ of length $\equiv 0 \pmod 4$ and of length $\equiv 2 \pmod 4$; $c \ge 19$ is proved by two small finite abstract enumerations $+$ hand proof, and $c \le 17$ by exhaustive search.

**Status:** Working note (December 25, 2026; the minor gap repair and typographical corrections from the independent audit have been incorporated into the text, see `audit-odd-c-tree-bridge.md`). Not peer-reviewed by human experts; no novelty claim is made.

## 0. Results Summary

| Statement | Status |
|---|---|
| **Theorem C** (GAP-2): $c \ge 5$ odd, $B$ a tree $\Rightarrow$ cycles through $e$ of lengths $\equiv 0$ and $\equiv 2 \pmod 4$ exist using at most two disjoint ears from $C$ | **PROVED** (computer-assisted; §2–§6) |
| Lemma 1 (counting: $\alpha \equiv \beta \equiv 2 \pmod 3$) | PROVED (by hand) |
| Lemma 2 (at most one same-class cherry) | PROVED (by hand) |
| Lemma 3 (at most three mixed cherries) | PROVED (computer-assisted: finite abstract enumeration, independent programs) |
| Lemma 4 ($c \ge 19 \Rightarrow$ a branch with three consecutive single-leaf internal vertices) | PROVED (by hand; relies on Lemmas 2, 3) |
| Lemma 5 (the majority class is a label interval) | PROVED (computer-assisted: finite abstract enumeration, independent programs) |
| Lemma 6 ($0$ and $L$ in the same minor class, middle class an interval $\Rightarrow$ contradiction) | PROVED (by hand; no computer) |
| Small $c$: exhaustive search for $c = 5..17$ (all trees), no two-ear strict labeling | COMPUTED (independent programs; audit also verified $c = 19$) |
| Listing of labelings where one ear fails for $c = 5..13$; explicit example ($TL_c$) for every odd $c \ge 5$ | COMPUTED + by hand, §7 |

Skeleton of the proof: in a counterexample there are two phase classes $X, M$. Counting leaves neither class empty; the cherry bound (at most $4$) forces a long branch; alongside this branch the abstract system pushes $M$ to the two ends of the label range; counting forces $M$ to contain both endpoints ($0$ and $L$); a short parity computation along the $0$–$L$ path reduces the tree to a caterpillar and the labels to the order $L - i$, which is impossible mod 4. Density (bijectivity onto $\{0, \dots, L\}$) is used in Lemmas 1, 2, 5 (interval reading), and 6; oddness of $c$ is used in Lemma 1 ($0, L \in M$ and $\bar X \neq \emptyset$ used in Lemma 2) and in the final step of Lemma 6. (For even $c$, the same conditions genuinely admit solutions: §6.)

## 1. Setup

$T' = G - E(C)$: a tree with leaves $u_0..u_L$ (labels $0..L$, with $L = c - 1$ even) and internal vertices of degree $3$; $d = T'$-distance. The ear $(i, j)$ is unique, with $D = d(i, j) - 2 - |i - j|$. Two ears are disjoint $\Longleftrightarrow$ their $T'$-paths are vertex-disjoint. Cycle lengths: single ear $c + 2 + D$; serial $c + 4 + D_1 + D_2$; crossing ($i_1 < i_2 < j_1 < j_2$) $c + 4 + D_1 + D_2 + 2(j_1 - i_2)$ (`proof-even-c-tree-bridge.md` Lemma 1.1; moreover, independent programs compute cycle lengths directly by counting vertices without relying on the formula).

**Counterexample hypothesis.** Suppose one of the two even residues ($y$) never appears using at most two ears. Set $\tau :\equiv y - c - 2 \pmod 4$; since $c$ is odd, $\tau \in \{1, 3\}$. Then: (S1) $D \not\equiv \tau$; (S2) for any serial disjoint pair, $D_1 + D_2 \not\equiv \tau + 2$; (S3) for any crossing disjoint pair, $D_1 + D_2 + 2(j_1 - i_2) \not\equiv \tau + 2$. We call these three conditions **$\text{strict}(\tau)$**.

Let $\chi$ be the 2-coloring of $T'$; the class of label $a$ is $\chi(a) + a \pmod 2$. Then $a, b$ lie in the same class $\Longleftrightarrow d(a, b) \equiv |a - b| \pmod 2 \Longleftrightarrow D$ is even.
- **(O1)** If $a, b$ are in different classes, then $d(a, b) \equiv |a - b| + \tau \pmod 4$. [$D$ is odd and $D \not\equiv \tau \Rightarrow D \equiv \tau + 2$.]
- **(O2)** If $x < y$ are in the same class and $u < v$ are in different classes with disjoint paths: serial ($v < x$ or $y < u$): $d(x, y) \equiv y - x$; crossing $u < x < v < y$: $d(x, y) \equiv y - x + 2(v - x)$; crossing $x < u < y < v$: $d(x, y) \equiv y - x + 2(y - u)$; nested: no condition (mod 4).

**Reflection.** The map $i \mapsto L - i$ preserves all $D$ values and the crossing term $(j_1 - i_2)$; hence $\text{strict}(\tau)$ is preserved.

## 2. Counting and Cherries

**Lemma 1.** Let $A, B$ be the two classes; let $\alpha = \#(\text{even labels of } A) - \#(\text{odd labels of } A)$, and $\beta$ analogously for $B$. When $c$ is odd, $\alpha \equiv \beta \equiv 2 \pmod 3$.
*Proof.* Count the edges of $T'$ from the two color classes: $c_0 + 3n_0 = c_1 + 3n_1$, so the numbers of leaves of each color satisfy $c_0 \equiv c_1 \pmod 3$. The leaves with $\chi = 0$ are the even labels of $A$ together with the odd labels of $B$; thus $c_0 - c_1 = \alpha - \beta \equiv 0$. In $0..L$, even labels outnumber odd labels by one: $\alpha + \beta = 1$. Hence $2\alpha \equiv 1$, so $\alpha \equiv 2 \pmod 3$. $\square$ In particular, neither class is empty.

**Cherry:** two leaves $\{x < y\}$ with a common neighbor; $d = 2$, $g = y - x$. A cherry is *mixed* if its leaves lie in different classes ($g$ odd). The path of a cherry is a single internal vertex, so it is disjoint from every ear that does not contain its leaves.

**Lemma 2.** A counterexample has at most one same-class cherry.
*Proof.* Let $S = \{x < y\} \subset X$, so $g$ is even. For any $a \in \bar X$: $d(a, x) = d(a, y)$ and (O1) $\Rightarrow |a - x| \equiv |a - y| \pmod 4$: if $a \notin [x, y]$ then $g \equiv 0$; if $a \in (x, y)$ then $g \equiv 2(a - x)$.
(i) $g \equiv 2$. Then $\bar X \subset (x, y)$ and $a - x$ is odd. If $x > 0$, then $0 \in X$; taking $a \in \bar X$, the pair $(0, a)$ is of type $u < x < v < y$: $2 \equiv g + 2(a - x)$, making $a - x$ even, a contradiction. By reflection, $y = L$. Thus $S = \{0, L\}$ and all labels of $\bar X$ are odd.
(ii) $g \equiv 0$, hence $g \ge 4$. For every $a \in \bar X \cap (x, y)$, $a - x$ is even. By (O2) serial, there cannot be two labels of different classes on the same side of $S$. If $u < x < v < y$ with $u, v$ in different classes, then $v - x$ is odd; if $x < u < y < v$ with $u, v$ in different classes, then $y - u$, i.e., $u - x$, is odd. Thus the set $E = \{x + 2, x + 4, \dots, y - 2\} \neq \emptyset$ lies in the same class as every label outside $[x, y]$. If the exterior is non-empty, then $\text{ext} \cup E$ lies in a single class $Z$; if $Z = X$ then $\bar X = \emptyset$ (contradicting Lemma 1); hence $Z = \bar X$ and $X = \{x, y\} \cup \{x + 1, x + 3, \dots, y - 1\}$. If the exterior is empty, then $S = \{0, L\}$, $\bar X \subset E$, and all labels of $\bar X$ are even.

*Uniqueness.* Suppose $S \neq S'$ are two same-class cherries (they are disjoint sets). If one is $\{0, L\}$, then the other, $S' = \{x' < y'\}$, has non-empty exterior and its class contains both $x'$ and $x' + 1$. Let $X$ be the class of $S$; since $\bar X$ has constant parity, $S' \subset X$; then for $S'$, $\bar X \supseteq \text{ext} \ni 0$, whereas $0 \in S \subset X$: contradiction. If both are of the "non-empty exterior" type: they cannot be in the same class (otherwise the class's minimum would be $x = x'$ and maximum $y = y'$). If $S \subset X$ and $S' \subset \bar X$, then $X \subset [x, y]$ and $\bar X \subset [x', y']$; assume $0 \in X$, so $x = 0$, $1 \in X$, and $2 \in E \subset \bar X$ ($g \ge 4$); then $x' = \min \bar X = 2$ and $3 = x' + 1 \in \bar X$, while $3 = x + 3 \le y - 1$ is an odd shift so $3 \in X$: contradiction. $\square$

**Lemma 3 (computer-assisted).** A counterexample has at most three mixed cherries.
*Proof.* Let $p_1, \dots, p_4$ be the parents of four mixed cherries, $\{a_k, b_k\}$ their leaves, and $r_{kl} = d(p_k, p_l)$. The following ears depend only on the cherries: each cherry ear ($D = -|a_k - b_k|$) and the ear between one leaf of cherry $k$ and one leaf of cherry $l$ for $k \neq l$ ($D = r_{kl} - |\text{diff}|$). Distinct cherry ears are disjoint; a $k$–$l$ ear is disjoint from the cherry ear of $m \notin \{k, l\}$ (since $p_m$ is a leaf of $B$). Applying (S1)–(S3) to these yields conditions depending only on the linear order of the eight labels, their residues mod 4, and $r_{kl} \bmod 4$: a finite system. Enumeration: for $K = 1, 2, 3, 4$ cherries there are $1, 14, 12, \mathbf{0}$ configurations (for $\tau = 1$ and $\tau = 3$ separately); with the tree-parity filter, $1, 14, 4, 0$ (multiplying by $2$ for class-name swap gives $2, 28, 8, 0$; independent programs agree). $\square$

**Lemma 4.** In any counterexample with $c \ge 19$, $T'$ has three consecutive internal vertices $s_1, s_2, s_3$ such that each $s_i$ has exactly one leaf neighbor $\ell_i$. On each side of this branch there is a cherry, and at least one of these two cherries is mixed.
*Proof.* The leaves of $B = T' - \text{leaves}$ are the cherry parents: there are $K \le 3 + 1 = 4$ of them. Degree-2 vertices of $B$ have exactly one leaf in $T'$, and degree-3 vertices of $B$ have none. Thus $c = 2K + (\text{number of degree-2 vertices})$. The degree-2 vertices lie along at most $2K - 3 \le 5$ edges of the branching tree ($1$ edge when $K = 2$). If each edge had at most $2$ such vertices, then $c \le 8 + 10 = 18$. Each of the two components outside the branch has an internal vertex adjacent to $s_1$ (resp. $s_3$), so each component contains at least two leaves and hence a cherry. At most one of them is a same-class cherry (Lemma 2). $\square$

Call the side containing a mixed cherry the "left"; denote the left cherry by $\{p, q\}$ and the right cherry by $\{r, s\}$.

## 3. Lemma 5: Interval Structure (Computer-Assisted)

**Lemma 5.** In any counterexample with $c \ge 19$, $\ell_2$ and $\ell_3$ lie in the same class ($X$), and $X$ is a label interval: $x_1 < z < x_2$ with $x_1, x_2 \in X \Rightarrow z \in X$.

*Proof.* Base: the subtree spanned by the leaves $p, q, \ell_1, \ell_2, \ell_3, r, s$. The restriction of $\text{strict}(\tau)$ to ears whose endpoints lie in a subset of leaves depends only on (a) the linear order of the subset's labels, (b) the residues of the labels mod 4, and (c) the topology of the spanned tree (with degree-2 vertices suppressed) and its edge lengths mod 4. (Disjointness is read from (c): in a cubic tree, two intersecting paths either share a vertex incident to three edges used by the paths or their intersection ends at a branching vertex; in either case they share a branching vertex.)

Hence all possible configurations are finite, and adding a leaf (choice of edge to subdivide, subdivision position mod 4, pendant length $h$, label rank and residue) generates them all. For the pendant length, $h \in \{1, 2\}$ suffices: if we increase the pendant length of an added leaf $y$ by $2$ and shift the label of $y$ by $2 \pmod 4$ without altering the linear order (inserting multiples of 4 preserves the order), then in every pair involving $y$ both $d$ and $|\text{label difference}|$ change by $2 \pmod 4$, leaving $D$ unchanged; the crossing term $2(j_1 - i_2)$ changes by a multiple of $4$; and since the parities of $d$ and the label are preserved, classes and topology remain unchanged. If a second added leaf attaches to the pendant edge of the first, this shift of $2$ is placed on the $y$-side segment of that edge and the same bijection holds. (Allowing the programs also to subdivide the pendant edges of the cherry/branch leaves and the $s_i s_{i+1}$ edges searches a superset of the extensions realizable in $T'$; the absence of forbidden words in this superset does not weaken the result. Furthermore, the independent audit also verified the unreduced scan with $h \in \{1, 2, 3, 4\}$.)

Enumeration (up to class-name swap and reflection; two independent programs and a third program in the audit produce identical counts):
- Base (left cherry mixed, right cherry arbitrary): $193$ configurations. In all of them $\ell_2, \ell_3$ lie in the same class, which is the majority class; the labels of the other class $M$ lie at the very start/end of the order (word of the form $M \dots M X \dots X M \dots M$).
- Adding any one leaf to the base: $21{,}036$ configurations ($5{,}787$ adding only an $M$-leaf), all having word $M^* X^* M^*$.
- Adding first an $M$-leaf and then an $X$-leaf to the base: $474{,}169$ configurations (same for $\tau = 1$ and $\tau = 3$), none having a word outside $M^* X^* M^*$.

Suppose $z \in M$ and $x_1 < z < x_2$ with $x_1, x_2 \in X$. If $\ell_2 < z$ then $(\ell_2, z, x_2)$, and if $\ell_2 > z$ then $(x_1, z, \ell_2)$, is a bad triple; outside the base it uses at most one $M$-leaf ($z$) and one $X$-leaf. Then $\text{Base} \cup \{z, x\}$ lies in one of the three enumerations above and its word is not of the form $M^* X^* M^*$: contradiction. $\square$

**Corollary 5.1.** In any counterexample with $c \ge 19$, $0, L \in M$ and $X = [p, q]$ is an interval ($0 < p, q < L$).
*Proof.* Since $X$ is an interval, $\alpha_X \in \{-1, 0, 1\}$; by Lemma 1, $\alpha_X \equiv 2$, so $\alpha_X = -1$: the interval starts and ends with odd labels. Both $0$ and $L$ are even. $\square$

## 4. Lemma 6: Final Contradiction (By Hand)

**Lemma 6.** Let $L \ge 8$ be even. Suppose $T'$ is densely labeled and $\text{strict}(\tau)$ with $\tau$ odd; $X = [p, q]$ is one class and $0, L$ lie in the other class ($M$); and $s_2 s_3$ are adjacent internal vertices whose respective leaf neighbors are $\ell_2, \ell_3 \in X$. This is impossible.

*Proof.* Let $P_0$ be the $0$–$L$ path in $T'$, with internal vertices $v_1, \dots, v_N$ starting from $0$; let $H_i$ be the subtree hanging from $v_i$. For a leaf $a \in H_i$, write $i(a) = i$ and $h(a) = d(a, v_i) \ge 1$.

*Step 1 (depth parity of $X$).* For $x \in X$, (O1) gives $d(0, x) \equiv x + \tau$ and $d(x, L) \equiv L - x + \tau$. Their sum minus $d(0, L)$ is $2h(x) \equiv L + 2\tau - d(0, L)$: hence the parity of $h(x)$ is constant across all $x \in X$. If both $s_2, s_3$ lay outside $P_0$, then $\ell_2, \ell_3$ would lie in the same $H_i$ with depths differing by $1$: contradiction. If $s_2 \in P_0$ and $s_3 \notin P_0$ (or vice versa), then $P_0$ would pass from $s_2$ to $\ell_2$, making $\ell_2$ an endpoint of $P_0$; but $0, L \in M$. Hence both lie on $P_0$, so $\ell_2, \ell_3$ are the sole leaves of two consecutive indices ($a, a + 1$) with $h = 1$. Consequently, for every $x \in X$, $h(x)$ is odd and
$$(1) \quad x \equiv i(x) + h(x) - \tau \pmod 4; \quad \text{in particular, } x \equiv i(x) \pmod 2.$$

*Step 2 (lower $M$-leaves).* Let $m \in M$ with $0 < m < p$, $g = i(m)$, $h_m = h(m)$. For any $x \in X$ with $i(x) < g$, (O1) and (1) give $g - i(x) + h(x) + h_m \equiv x - m + \tau \equiv i(x) + h(x) - m$, i.e., $2i(x) \equiv g + h_m + m \pmod 4$: all such $x$ have the same parity of $i(x)$. Since the indices of $\ell_2$ and $\ell_3$ are consecutive, both cannot lie to the left of $g$; and $H_a, H_{a+1}$ are single $X$-leaves, so $g \notin \{a, a + 1\}$. Thus $g < a$. Applying (O1) with $w \in \{\ell_2, \ell_3\}$ gives $i(w) - g + h(w) + h_m \equiv w - m + \tau \equiv i(w) + h(w) - m$, i.e.,
$$(2) \quad h_m \equiv g - m \pmod 4.$$
By reflection (reversing both labels and the path), for upper $M$-leaves ($q < m < L$) we have $i(m) > a + 1$ and the symmetric version of (2). No $H_j$ can contain both a lower and an upper $M$-leaf.

*Step 3 (every $H_j$ is a single leaf).* For two leaves $k, k'$ of $H_j$, let $\lambda \ge 1$ be the depth of the vertex on their path closest to $v_j$, so $d(k, k') = h + h' - 2\lambda$. We show that $\lambda$ is even in every case.
- *(XX)* $x < y \in X$. By (1), $y - x \equiv h(y) - h(x)$, which is even. Then $w = x + 1 \in X$ (since $X$ is an interval) and $x < w < y$; by (1), $i(w) \not\equiv j \pmod 2$, so $i(w) \neq j$. If $i(w) < j$, the $(0, w)$ path is disjoint from $H_j$ and $0 < x < w < y$, so (O2) gives $d(x, y) \equiv y - x + 2(w - x) = y - x + 2$. If $i(w) > j$, the $(w, L)$ path is disjoint and $x < w < y < L$, so $d(x, y) \equiv y - x + 2(y - w) \equiv y - x + 2$. In both cases $h(x) + h(y) - 2\lambda \equiv h(y) - h(x) + 2$, so $2\lambda \equiv 2h(x) - 2 \equiv 0$.
- *(MX)* $m$ a lower $M$-leaf, $x \in X$. By (O1), (1), (2): $h_m + h(x) - 2\lambda \equiv x - m + \tau \equiv j + h(x) - m \equiv h_m + h(x)$, so $2\lambda \equiv 0$. Upper $M$-leaf: by reflection.
- *(MM)* $m < m'$ two lower $M$-leaves. Take $w = \ell_2$: $i(w) > j$ (Step 2), the $(w, L)$ path is disjoint from $H_j$, and $m < m' < w < L$ is serial; by (O2) and (2), $d(m, m') \equiv m' - m \equiv h_m - h_{m'}$. Thus $h_m + h_{m'} - 2\lambda \equiv h_m - h_{m'}$, giving $2\lambda \equiv 2h_{m'}$. Moreover, the same-class pair $(0, m)$ and $(w, L)$ satisfy $0 < m < w < L$ (serial, disjoint paths): $g + h_m \equiv m \pmod 4$, which with (2) gives $2g \equiv 2m$, so $h_m \equiv g - m$ is even. The same holds for $m'$: $h_{m'}$ is even, hence $\lambda$ is even. Two upper $M$-leaves: by reflection.

If $H_j$ had more than one leaf, its root (at depth $1$) would branch into two subtrees, and picking one leaf from each branch would give $\lambda = 1$: contradiction. Therefore every $H_j$ is a single leaf, with $h = 1$.

*Step 4 ($M = \{0, L\}$).* If there were a lower $m \in M$, then $h_m = 1$ would be odd; yet the second computation in (MM) (which holds for a single $m$) shows $h_m$ is even. Contradiction; for upper $m$, apply reflection. Hence $M = \{0, L\}$, $X = [1, L - 1]$, $N = L - 1 \ge 7$, and for the leaf $x_i$ of $v_i$,
$$(3) \quad x_i \equiv i + 1 - \tau \pmod 4, \quad x_i \equiv i \pmod 2, \quad d(x_i, x_j) = |i - j| + 2.$$

*Step 5 (order).* Claim: $i < j$ with $i \equiv j \pmod 2 \Rightarrow x_i > x_j$. First, for $i < j$, (3) gives: if $x_i < x_j$ then $d(x_i, x_j) \equiv (x_j - x_i) + 2$; if $x_i > x_j$ and $i \equiv j \pmod 2$, then $d(x_i, x_j) = j - i + 2 \equiv (x_i - x_j) + 2$ (since $2(j - i) \equiv 0$). Thus for every pair of indices of the same parity,
$$(4) \quad d(x_i, x_j) \equiv |x_i - x_j| + 2 \pmod 4.$$
Suppose $i < j$ have the same parity and $x = x_i < y = x_j$; let $k$ be a third index of the same parity, $z = x_k$ ($z \equiv x \equiv y \pmod 2$; such $k$ exists because $N \ge 7 \ge 6$).
- $k < i$: the $(0, z)$ path is disjoint from the $x$–$y$ path. In the serial case $z < x$ and the crossing case $x < z < y$ ($2(z - x) \equiv 0$), (O2) yields $d(x, y) \equiv y - x$, contradicting (4). If $z > y$, apply (O2) to the $x$–$z$ pair (indices $k < i$) with the disjoint path $(y, L)$: $x < y < z < L$, so $d(x, z) \equiv z - x + 2(z - y) \equiv z - x$, contradicting (4).
- $k > j$: identical by reflection.
- $i < k < j$: if $z > x$, then the pair $(i, k)$ with $x < z$ and third index $j > k$ falls into the "$k > j$" case: contradiction. If $z < x$, then $z < y$, and the pair $(k, j)$ with third index $i < k$ falls into the "$k < i$" case: contradiction. This proves the claim.

*Step 6.* By (3), odd labels of $[1, L - 1]$ go to odd indices and even labels to even indices, and by Step 5 they are strictly decreasing within each parity. Since $L$ is even, the odd labels are $1..L - 1$ and the odd indices are $1..L - 1$; the even labels are $2..L - 2$ and the even indices are $2..L - 2$. Hence $x_i = L - i$. By (3), $L - i \equiv i + 1 - \tau$, so $2i \equiv L - 1 + \tau \pmod 4$ for every $i$; $i = 1$ and $i = 2$ contradict each other. $\square$

## 5. Theorem C

**Theorem C.** Let $G$ be a 3-connected cubic graph, $e \in E(G)$, $C$ a peripheral cycle through $e$ of odd length $c = |C| \ge 5$, and suppose $G - V(C)$ is a tree ($n = 2c - 2$). Then using at most two disjoint ears from $C$ (single, serial, or crossing), there exist cycles through $e$ of length $\equiv 0 \pmod 4$ and of length $\equiv 2 \pmod 4$.
*Proof.* A counterexample satisfies $\text{strict}(\tau)$ for some $\tau \in \{1, 3\}$ (§1). For $c \ge 19$: Lemma 4, Lemma 5, Corollary 5.1, and Lemma 6 yield a contradiction. For $c \le 17$: exhaustive search (§6) finds no $\text{strict}(\tau)$ labeling on any tree for $c = 5, 7, \dots, 17$. $\square$

(For $c = 3$: $G = K_4$; the cycles through $e$ have lengths $3, 3, 4, 4$, with none $\equiv 2 \pmod 4$, so the exclusion is necessary.) Combined with Theorem A ($c$ even, `proof-even-c-tree-bridge.md`): **if $B$ is a tree and $G \neq K_4$, then (PE2) holds for every $c$.**

## 6. Small $c$: Exhaustive Search (COMPUTED)

Labeling counts are given without dividing out tree automorphisms (the independent audit `audit-odd-c-tree-bridge.md` verified the entire table and additionally all $5{,}098$ trees at $c = 19$ with an independent program).

| $c$ ($n$) | Number of trees | No $0 \pmod 4$ with 1 ear | No $2 \pmod 4$ with 1 ear | Missing a residue with 2 ears |
|---|---|---|---|---|
| 5 (8) | 1 | 8 | 0 | 0 |
| 7 (12) | 2 | 32 | 64 | 0 |
| 9 (16) | 6 | 112 | 0 | 0 |
| 11 (20) | 18 | 1,168 | 20,960 | 0 |
| **13 (24)** | 66 | 25,624 | 0 | **0** |
| 15 (28) | 265 | – | – | 0 |
| 17 (32) | 1,132 | – | – | 0 |

Because this search covers all trees, the $c \le 17$ range does not depend on Lemmas 2 and 3. The tree-bridge slice of $n = 24$ ($c = 13$) has no exceptions with two ears, whereas one ear fails in $25{,}624$ labelings.

**Side check of Lemma 6 (even $c$).** $\text{strict}(\tau)$ labelings with both classes non-empty: for $c = 8, 12, 16$, there are $8$ labelings at $\tau = 1$ (a single orbit) and $0$ at $\tau = 3$; for $c = 10, 14$, there are $8$ at $\tau = 3$ (a single orbit) and $0$ at $\tau = 1$. In all of them $M = \{0, L\}$ and the tree is a caterpillar; the labels form a pairwise-swapped ladder along the spine (e.g., at $c = 10$: $7, 8, 5, 6, 3, 4, 1, 2$). This is exactly what Steps 1–5 predict: decreasing within each parity. This pairwise-swapped matching requires $|X| = c - 2$ to be even; when $c$ is odd, that is the contradiction in Step 6.

## 7. Labelings Where One Ear Fails

- Orbit counts (modulo $\text{Aut}(T')$): $c = 5: 1$; $c = 7: 8 + 2 = 10$; $c = 9: 12$; $c = 11: 1{,}297 + 86 = 1{,}383$; $c = 13: 1{,}088$ (reflection not additionally factored out).
- **Infinite family (PROVED, by hand): every odd $c \ge 5$.** $TL_c$ ("triangle-capped ladder"): spine $v_1 \dots v_{L-1}$, where $v_i$ has leaf $i$, plus leaf $0$ at $v_1$ and leaf $L$ at $v_{L-1}$. For $1 \le i < j \le L - 1$: $d = j - i + 2$, $D = 0$. For $(0, i)$: $d = i + 1$, $D = -1$. For $(i, L)$: $d = L - i + 1$, $D = -1$. For $(0, L)$: $d = L$, $D = -2$. The only odd $D$ is $-1$, so the only even cycle length from one ear is $c + 1$. With two ears: $(0, 1)$ [$D = -1$] and $(2, 3)$ [$D = 0$] are serial and disjoint, giving length $c + 3$. Thus for every odd $c \ge 5$ there is a tree bridge where one ear fails; the bound "two" in Theorem C is sharp. (Also verified directly by computation for $c = 5..41$.)

## 8. Open Strengthenings

- No open subcases remain inside the target statement.
- The finite enumerations of Lemma 3 and Lemma 5 in this proof rely on program output (neither human-readable nor Lean-verified).
- The "exact difference 2" form (PE2★) is not addressed here; only mod 4 is established.
- There is no complete classification of labelings where one ear fails; only the $c \le 13$ listing and the $TL_c$ family are given.
- The case of odd $c$ with a bridge containing a cycle is outside the scope of this file (see `proof-odd-c-bridge-with-cycle.md`).
