STATUS: PARTIAL

# Single-ear cycles in bipartite cyclic bridges (Theorems 1–2), two-ear cycles in general bridges (Theorem 3), and bridges with odd cycles

December 24, 2026 · DRAFT. No independent external review or human expert refereeing; no literature search performed (no priority claim). Labels: PROVED (complete proof in this file; external theorems cited by name) · COMPUTATION · CONJECTURE · [GAP].

## 0. Summary of Results

| Statement | Status |
|---|---|
| **Theorem 1.** $c$ even, $B$ contains a cycle, and $B$ is BIPARTITE $\Rightarrow$ there is a single ear with $D \equiv 0 \pmod 4$ (for all $n$, all $\mu$) | PROVED (using [LM] Theorems 4.3 and 4.4) |
| **Theorem 2.** $c$ odd, $B$ is bipartite, and $B$ contains a cycle $Z$ that is peripheral in $G$ with $4 \mid |Z|$ $\Rightarrow$ there exist ears with $D \equiv 1$ and $D \equiv 3 \pmod 4$ (on the same pair of endpoints) | PROVED (no external theorem) |
| **Theorem 3.** $c$ even and $c \ge 4\mu + 14$ ($\mu = |E(B)| - |V(B)| + 1$, the cyclomatic number / independent cycle count of $B$) $\Rightarrow$ a witness with at most TWO ears exists | PROVED, relies on Lemma K (Lemma K is computer-assisted) |
| Corollary 3.2. $c$ even, $\mu = 1 \Rightarrow$ a witness with at most two ears exists for all $c$ | PROVED + COMPUTATION ($c \le 16$, single program) |
| **Proposition 4.** Unicyclic $B$, $|Z|$ odd, no $D \equiv 0$ ear $\Rightarrow$ $|Z| \le 11$ and every branch except at most two gates has a specific form with $1$, $2$, or $4$ leaves | PROVED + COMPUTATION (finite abstract system, two programs) |
| GAP-1, $c$ even, $B$ non-bipartite (contains an odd cycle) | **OPEN** [GAP-1] |
| GAP-1, $c$ odd, cases outside Theorem 2 | **OPEN** [GAP-2] |

Together, Theorem 1 and [GAP-1] cover the entire even-$c$ case: when $c$ is even, GAP-1 is equivalent to "if $B$ contains an odd cycle, then there is a $D \equiv 0$ ear." Combined with Theorem A in `proof-even-c-tree-bridge.md`: whenever $c$ is even and $B$ is bipartite (including trees), $e$ lies on cycles of lengths $0$ and $2 \pmod 4$.

[LM] = Lyngsie–Merker, *Cycle lengths modulo $k$ in large $3$-connected cubic graphs*, Adv. Comb. 2021:3 (arXiv:1904.05076); statements were read from the full text, while their proofs were not re-verified here.
- **4.3:** $G$ is $2$-connected, subcubic, and every vertex other than $x, y, z$ has degree $3 \Rightarrow$ there exist two $x$–$y$ paths whose lengths differ by $1$ or $2$.
- **4.4:** $G$ is $2$-connected, exactly $x_1, x_2, y, z$ have degree $2$ and all other vertices have degree $3$; $x_1, x_2$ are non-adjacent and are not opposite vertices of a $4$-cycle $\Rightarrow$ there exist two $x_1$–$x_2$ paths whose lengths differ by $1$ or $2$.

## 1. Setup and Common Lemmas

Let $H := G - E(C)$, consisting of $B$ together with leaves $u_0, \dots, u_L$ (where $u_i$ is attached to $b_i$). Every vertex of $B$ has degree $3$ in $H$. Denote by $d_G(W)$ the number of edges leaving $W \subset V(B)$ (including leaf edges). Since $G$ is $3$-edge-connected, $d_G(W) \ge 3$ for every nonempty $W \subset V(B)$. "Rigid$(0)$" means that no ear satisfies $D \equiv 0 \pmod 4$. A **leg** is a path from a vertex $z_p$ of a cycle $Z \subset B$ to a leaf, whose internal vertices and endpoint lie outside $Z$.

**Lemma 1.1 (peripheral $Z$; PROVED).** If $B$ contains a cycle, then $B$ contains a cycle $Z$ such that $G - V(Z)$ is connected and $Z$ is chordless. Consequently, every $z \in Z$ has a unique edge leaving $Z$, every component of $H - V(Z)$ contains at least one leaf, every leaf is reachable from $Z$ by a leg, and every $z \in Z$ reaches some leaf by a leg.

*Proof.* Choose $Z \subset B$ so that the component $X$ of $G - V(Z)$ containing $C$ is as large as possible. Suppose the edge leaving $Z$ at some $z \in Z$ does not go to $X$: then it is either a chord of $Z$ or goes to another component $Y$ of $G - V(Z)$. In either case, $Y$ (or the chord) has at least two attachments $y_1, y_2 \in Z$. Since $G$ is connected, $X$ has an attachment $x \in Z$, and by cubicity $x \ne y_1, y_2$. Replacing the open $y_1$–$y_2$ arc of $Z$ containing $x$ with a path through $Y$ yields a cycle $Z' \subset B$ for which $X \cup \{x\}$ is connected in $G - V(Z')$, contradicting maximality. Thus all edges leaving $Z$ go to $X$, and there is no other component. A leaf-free component of $H - V(Z)$ would not touch $C$, hence would be separate from $X$. The final two claims follow from the connectivity of $B$. $\blacksquare$

**Lemma 1.2 (phase; PROVED).** Let $B$ be bipartite with $2$-coloring $\chi$, and set $\pi(i) := \chi(b_i) + i \pmod 2$. Under Rigid$(0)$, for any $i \ne j$ of the same phase, EVERY $b_i$–$b_j$ path $R$ in $B$ satisfies $|R| \equiv |i - j| + 2 \pmod 4$ (since $D$ is even and $\not\equiv 0$). Let the phase classes be $A, \bar{A}$; denote one class by $P$ and the other by $\bar{P}$.

**Lemma 1.3 (color count; PROVED).** If $B$ is bipartite and $a_\chi$ is the number of labels $i$ with $\chi(b_i) = \chi$, then $a_0 \equiv a_1 \pmod 3$.

*Proof.* $|E(B)| = 3n_0 - a_0 = 3n_1 - a_1$. $\blacksquare$

**Lemma 1.4 ($3$-gate region; PROVED, [LM] 4.3).** If $B$ is bipartite, $W \subset V(B)$, $d_G(W) = 3$, and $G[W]$ contains a cycle, then Rigid$(0)$ fails.

*Proof.* Both $W$ and $V \setminus W$ are connected (otherwise some piece would have cut size $\le 1$). Contract $V \setminus W$ to a single vertex $\omega$: the resulting graph is cubic and $3$-edge-connected; since $|W| > 1$, the three outgoing edges have distinct endpoints in $W$ (if two shared an endpoint $g$, then $d_G(W \setminus \{g\}) \le 2$). The contracted graph is simple and $3$-connected, so $G[W] = (\text{contracted graph}) - \omega$ is $2$-connected with exactly three degree-$2$ vertices. By edge-Menger, there are three edge-disjoint paths from $W$ to $C$; they use the three outgoing edges, are vertex-disjoint in $B \setminus W$ (degree $3$), and end at distinct leaves. Two of these three leaves, say $i$ and $j$, have the same phase. By [LM] 4.3, between their two exits in $W$ there exist two paths whose lengths differ by $1$ or $2$; by bipartiteness the difference is exactly $2$. This yields two $b_i$–$b_j$ paths whose lengths differ by $2$, contradicting Lemma 1.2. $\blacksquare$

**Lemma 1.5 (bridge edge; PROVED).** Suppose $B$ is bipartite and contains a cycle, Rigid$(0)$ holds, $|P| \ge 3$, and $j \in P$ is neither the minimum nor the maximum label of $P$. Then $B$ has a bridge edge $f_j$ such that the component $W_j$ of $H - f_j$ containing $u_j$ contains only $j$ from $P$, and at least one leaf from $\bar{P}$.

*Proof.* Let $w = b_j$. (a) If $w$ carries another leaf $u_y$, take $f_j$ to be the unique $B$-edge at $w$ and $W_j = \{w, u_j, u_y\}$. If $y \in P$, then $|j - y| \equiv 2$; since $j$ is not extremal in $P$, there is some $k \in P$ such that $j$ lies between $y$ and $k$. The $w$–$b_k$ path has length both $\equiv |j - k| + 2$ and $\equiv |y - k| + 2 = |j - k| + |y - j| + 2$, forcing $|y - j| \equiv 0$, a contradiction.

(b) Otherwise $w$ has two $B$-neighbors $w_1, w_2$. *Claim:* In $H - w - u_j$, there do not exist two vertex-disjoint paths from $\{w_1, w_2\}$ to two distinct leaves of $P \setminus \{j\}$. Suppose there are, ending at $i, k$. If $i$ and $k$ lie on opposite sides of $j$, the lengths from $w$ are $\equiv |j - i| + 2$ and $\equiv |k - j| + 2$, so the combined $b_i$–$b_k$ path has length $\equiv |k - i| + 4 \equiv |k - i|$, a contradiction. If $i$ and $k$ lie on the same side of $j$, pick $l \in P$ on the opposite side of $j$ and take a path from $u_l$ to the union of the two paths ($H$ is connected, and $w$ can only be entered via $w_1$ or $w_2$, so the path hits one of the two paths first); rerouting the hit path to $l$ produces a disjoint pair with endpoints on opposite sides of $j$, a contradiction. By Menger's theorem, a single vertex $v$ separates $\{w_1, w_2\}$ from $P \setminus \{j\}$ in $H - w - u_j$. Since every component of $H - w - u_j$ contains $w_1$ or $w_2$, every leaf is reachable; since $|P \setminus \{j\}| \ge 2$, $v$ is not a leaf and has degree $3$. Let $W_0 := \{w, u_j\} \cup \{\text{vertices reachable from } \{w_1, w_2\} \setminus \{v\} \text{ in } H - w - u_j - v\}$: all edges leaving $W_0$ go to $v$, $W_0$ contains no leaf of $P \setminus \{j\}$, and $v$ has at least one edge leaving $W_0 \cup \{v\}$. If $v$ sends one edge to $W_0$, set $f_j$ to that edge and $W_j = W_0$; if $v$ sends two edges to $W_0$, set $f_j$ to the third edge at $v$ and $W_j = W_0 \cup \{v\}$. Since the other side contains $\ge 2$ leaves of $P$, $f_j$ is not a leaf edge. Finally, $d_G(W_j \cap B) \ge 3$ and the outgoing edges are $f_j$, $w u_j$, and the other leaf edges of $W_j$, so there is at least one more leaf in $W_j$, which must belong to $\bar{P}$. $\blacksquare$

**Lemma 1.6 (pure components $\Rightarrow$ small class; PROVED).** Under the hypotheses of Lemma 1.5, suppose $M \subset V(B)$ is nonempty, $G[M]$ is connected and bridgeless, all leaves lie in components of $H - M$, and the leaves of each component have a single phase ("pure"). Then $|P| \le 3$; moreover, if $|P| \ge 3$, then for any non-extremal $j \in P$ we have $M \subset W_j$ and the complement of $W_j$ contains $P \setminus \{j\}$.

*Proof.* Since $G[M]$ is bridgeless, $f_j \notin G[M]$, so either $M \subset W_j$ or $M \cap W_j = \emptyset$. In the latter case, $W_j$ lies in a single component of $H - M$ yet contains leaves of both phases, a contradiction. Suppose $|P| \ge 4$ and let $j, j' \in P$ be two distinct non-extremal elements. Let $U, U'$ be the complements of $W_j, W_{j'}$; then $U \supseteq P \setminus \{j\}$ and $U' \supseteq P \setminus \{j'\}$. In a connected graph, the sides of two bridge edges are nested or disjoint (or their complements are disjoint). Since $M$ lies outside both $U$ and $U'$, and $U \cap U' \supseteq P \setminus \{j, j'\} \ne \emptyset$, we must have $U \subset U'$ or $U' \subset U$. If $U \subset U'$, then $j' \in U \subset U'$, contradicting $j' \in W_{j'}$; the other case is symmetric. $\blacksquare$

## 2. Theorem 1

**Theorem 1 (PROVED, with [LM] 4.3 and 4.4).** Let $G$ be a $3$-connected cubic graph, $C$ an even peripheral cycle, $e \in C$, and suppose $B = G - V(C)$ is bipartite and contains a cycle. Then there exists an ear with $D \equiv 0 \pmod 4$. (The proof applies for all $c \notin \{3, 5\}$.)

*Proof.* Assume Rigid$(0)$. Let $Z$ be given by Lemma 1.1; $k = |Z|$ is even, with positions $0, \dots, k-1$, and let $E, O$ be the even- and odd-indexed vertices of $Z$.

**(I)** Suppose two vertex-disjoint legs from $z_p, z_q$ go to leaves $i, j$ of the same phase, and let $\delta$ be an arc length on $Z$ between them. The arcs of lengths $\delta$ and $k - \delta$ yield two $b_i$–$b_j$ paths, so Lemma 1.2 gives $k \equiv 2\delta \pmod 4$. Thus $\delta$ is even if $4 \mid k$, and $\delta$ is odd if $k \equiv 2 \pmod 4$.

**Step 1: in all cases $|A|, |\bar{A}| \le 3$.**

*Case $4 \mid k$.* For a class $P$: to $H - V(Z)$, add a vertex $s_E$ adjacent to the edges leaving $E$ and a vertex $s_O$ adjacent to the edges leaving $O$. Two vertex-disjoint paths from $\{s_E, s_O\}$ to $P$ would yield two disjoint $P$-legs from opposite-parity positions of $Z$, contradicting (I). By Menger, a single vertex $x$ separates $\{s_E, s_O\}$ from $P$. If $x = s_E$: (a) no leg from $O$ to $P$; if $x = s_O$: (b) no leg from $E$ to $P$; if $x$ is a leaf or an internal vertex $v$: (c) a single edge $f_P$ of $H$ separates $Z$ from all leaves of $P$ (if $x$ is a leaf, $P = \{x\}$ and $f_P$ is its leaf edge; if $x = v$, then $v$ sends $1$ or $2$ edges to the set $A_0$ reachable from $Z$ in $H - v$ and at least one edge toward $P$: if one edge, $f_P$ is that edge; if two, $f_P$ is the third edge at $v$). (If $\bar{A} = \emptyset$, condition (c) holds vacuously for $\bar{A}$ with $M_{\bar{A}} = V(H)$.)
– Both classes satisfy (c): let $M_P$ be the component of $H - f_P$ containing $Z$; then $M_A \cap M_{\bar{A}}$ is leaf-free and its outgoing edges lie in $\{f_A, f_{\bar{A}}\}$, giving $d_G \le 2$, a contradiction.
– $P$ satisfies (c), $\bar{P}$ does not: if $\bar{P} = \emptyset$, then (c) would hold vacuously for $\bar{P}$; hence $\bar{P} \ne \emptyset$. By symmetry, there is no leg from $O$ to $\bar{P}$. The component $Q$ of $H - V(Z)$ attached to any $o \in O$ has leaves (Lemma 1.1), all of which must lie in $P$. The $Z$-free side of $f_P$ is connected, contains all leaves of $P$, and lies in a single component of $H - V(Z)$; since $Q$ contains a $P$-leaf, that component is $Q$. Thus $Q$ is pure $P$ and all other components are pure $\bar{P}$.
– Neither satisfies (c): since every vertex of $Z$ has a leg, both cannot satisfy (a) and both cannot satisfy (b); hence $E$ reaches only one class and $O$ reaches only the other. All components are pure.

By Lemma 1.6 (with $M = V(Z)$), $|A|, |\bar{A}| \le 3$.

*Case $k \equiv 2 \pmod 4$.* For $\varepsilon \in \{E, O\}$ and class $P$, let $H_\varepsilon := H - (\text{vertices of } Z \text{ of the other parity})$. By (I), there do not exist two disjoint paths from $\varepsilon$ to $P$ in $H_\varepsilon$. By Menger, as above (if $x = z_p \in \varepsilon$, take $f$ to be the edge leaving $Z$ at $z_p$), either there is no path from $\varepsilon$ to $P$ in $H_\varepsilon$, or a single edge $f_\varepsilon^P$ separates $\varepsilon$ from $P$ in $H_\varepsilon$. Set $F_\varepsilon := \{f_\varepsilon^A, f_\varepsilon^{\bar{A}}\}$ (those that exist), let $M_\varepsilon$ be the vertices reachable from $\varepsilon$ in $H_\varepsilon - F_\varepsilon$, and set $M := M_E \cup M_O$. Then $M \supset Z$ is leaf-free, $G[M]$ is connected, and every edge leaving $M$ lies in $F_E \cup F_O$, so $d_G(M) \le 4$. Since $d_G(M) = 3$ is impossible by Lemma 1.4, we must have $d_G(M) = 4$, all four edges are distinct, and all four leave $M$. If $G[M]$ had a bridge edge, the two sides would have cut sizes summing to $6$, hence $3$ each, and the side containing $Z$ would contradict Lemma 1.4.

Let $R$ be a component of $H - M$. Then $R$ contains a leaf (otherwise $d_G(M \cup R) \le 4 - 3 = 1$). Let $f_\varepsilon^P$ be an outgoing edge connecting $M$ to $R$ (so $f_\varepsilon^P \in F_\varepsilon$). The endpoint $w$ of $f_\varepsilon^P$ in $M$ must lie in $M_\varepsilon$: if $w \notin M_\varepsilon$, then $w \in M_{\varepsilon'}$ ($\varepsilon' \ne \varepsilon$); since $w \notin Z$ (because $Z \cap M_{\varepsilon'} = \varepsilon'$, and $f_\varepsilon^P$ is an edge of $H_\varepsilon$ so it cannot be incident to $\varepsilon'$), $f_\varepsilon^P$ is also an edge of $H_{\varepsilon'}$ leaving $M_{\varepsilon'}$, whence $f_\varepsilon^P \in F_{\varepsilon'}$, contradicting that the four edges of $F_E \cup F_O$ are pairwise distinct. Now, if $R$ contained a $\bar{P}$-leaf, then a path from $\varepsilon$ inside $M_\varepsilon$ to $w$, across $f_\varepsilon^P$, and through $R$ to that $\bar{P}$-leaf would avoid $f_\varepsilon^{\bar{P}}$ (since $f_\varepsilon^{\bar{P}}$ leaves $M$ and does not lie inside $R$), contradicting that $f_\varepsilon^{\bar{P}}$ separates $\varepsilon$ from $\bar{P}$ in $H_\varepsilon$. Thus $R$ is pure, and Lemma 1.6 gives $|A|, |\bar{A}| \le 3$.

**Step 2: if $|P| = 3$, then $P = \{a, a + 1, a + 2\}$.** For the non-extremal $j \in P$, the complement $U$ of $W_j$ does not contain $M$ (or $Z$), is connected, lies in a pure component, and its leaves are exactly $\min P$ and $\max P$. Thus $d_G(U \cap B) = 3$, so by Lemma 1.4, $U \cap B$ is acyclic; for a tree on $n'$ vertices, $3n' - 2(n' - 1) = 3$ forces $n' = 1$. Hence $\min P$ and $\max P$ are attached to the same vertex, giving $0 \equiv (\max - \min) + 2 \pmod 4$. Since $c \le 6$, we have $\max - \min \le 5$, so $\max - \min = 2$.

**Step 3: counting.** If $\bar{A} = \emptyset$, then $|A| = c \ge 4$, contradicting Step 1. Since $c$ is even, $c \in \{4, 6\}$. Let $s$ be the phase of $A$; then $\chi(b_i) = s + i$ on $A$ and $s + i + 1$ on $\bar{A}$.
– $c = 6$: $\{0,1,2\} \mid \{3,4,5\}$. Color $s$: $0, 2, 3, 5$; other color: $1, 4$. Since $4 \not\equiv 2 \pmod 3$, this contradicts Lemma 1.3.
– $c = 4$, $(3,1)$: $\{0,1,2\} \mid \{3\}$ or $\{1,2,3\} \mid \{0\}$ gives color counts $(3, 1)$, contradiction.
– $c = 4$, $\{0,2\} \mid \{1,3\}$ gives color counts $(4, 0)$, contradiction.
– $c = 4$, $\{0,1\} \mid \{2,3\}$ or $\{0,3\} \mid \{1,2\}$: if some vertex $p \in B$ carried two leaves, then $d_G(B \setminus \{p\}) = 3$ and $B \setminus \{p\}$ would contain a cycle, contradicting Lemma 1.4. Hence $B$ has exactly four degree-$2$ vertices. If $B$ had a bridge edge, the two sides would have cut sizes $3 + 3$ and one would contain a cycle, contradicting Lemma 1.4. Thus $B$ is subcubic, bridgeless, and connected, hence $2$-connected. Let $i, i + 1$ be of the same phase ($0, 1$ or $1, 2$): every $b_i$–$b_{i+1}$ path has length $\equiv 3 \pmod 4$, so $b_i$ and $b_{i+1}$ are neither adjacent (length $1$) nor opposite vertices of a $4$-cycle (length $2$). By [LM] 4.4 and bipartiteness, there exist two $b_i$–$b_{i+1}$ paths whose lengths differ by exactly $2$, a contradiction. $\blacksquare$

*Remark.* The $4 \mid k$ and $k \equiv 2$ arguments in Steps 1–2 do not use consecutiveness of labels: even for sparse labelings, $|A|, |\bar{A}| \le 3$, so $c \le 6$.

**COMPUTATION (sparse bipartite search).** For bipartite cyclic $B$ with $|B| = 4 \dots 10$ ($\mu \le 4$), $c \le 10$, $G$ $3$-edge-connected, and labels in $0 \dots c+2$ ($|B| \le 8$) or $0 \dots c+1$ ($|B| = 9, 10$): all rigid examples found have class sizes $(2,2), (2,3), (3,3)$, with $0$ examples for $c \ge 7$. The bound is sharp. Theorem 1 itself is consistent with the exhaustive enumeration for $n \le 20$. The $c = 5$ exception is real (an example at $n = 14, c = 5, \mu = 3$).

**COMPUTATION (four-gate bipartite scan).** For bipartite $B$ with four degree-$2$ vertices and $|B| \le 16$: there are $4$ examples in which both pairs of gates are "tight" ($|B| = 4, 8, 12, 16$); in all four, the endpoints of each pair have the same color and residue $2$, so the opposite-color configuration of Step 3 does not occur.

## 3. Odd $c$: Theorem 2

**Theorem 2 (PROVED).** If $C$ is an odd peripheral cycle, $B$ is bipartite, and $B$ contains a chordless cycle $Z$ with $G - V(Z)$ connected and $|Z| \equiv 0 \pmod 4$, then there exist ears with $D \equiv 1$ and $D \equiv 3 \pmod 4$ for the same pair $(i, j)$; hence a single-ear witness exists.

*Proof.* Neither phase class is empty: if all labels had the same phase, the color counts would be $(c \pm 1)/2$, differing by $1$, contradicting Lemma 1.3. For opposite-phase $i, j$, $D$ is odd. Construct $\{s_E, s_O\}$ as in Step 1, and attach all $A$-leaves to $t_A$ and all $\bar{A}$-leaves to $t_{\bar{A}}$. If there were no two vertex-disjoint paths from $\{s_E, s_O\}$ to $\{t_A, t_{\bar{A}}\}$, a single vertex $x$ would separate them: $x$ cannot be $s_E$ or $s_O$ (every $z \in Z$ has a leg); $x$ cannot be $t_A$ or $t_{\bar{A}}$ (a leaf of the other phase is reachable from $Z$); $x$ cannot be a leaf $u_i$ (since $c \ge 3$, other leaves exist and remain reachable from $Z$ in $H - u_i$); if $x$ is an internal vertex, then (as in Step 1 (c)) a single edge separates $Z$ from all leaves, giving $d_G = 1$ for the leaf-free side, a contradiction. Hence there are two disjoint legs from opposite-parity positions of $Z$ to opposite-phase leaves $i, j$; then $\delta$ is odd and the two arcs differ by $k - 2\delta \equiv 2 \pmod 4$. $\blacksquare$

**COMPUTATION (Theorem 2 check).** For $|B| \le 12, c \le 9, \mu \le 5$: $1{,}538$ bridges with such a $Z$, $158{,}822$ two-class phase distributions: $0$ violations.

*Remaining case ($c$ odd, $B$ bipartite).* If every $G$-peripheral cycle in $B$ has length $\equiv 2 \pmod 4$, the same network argument yields only that each of $E$ and $O$ either reaches a single phase or is separated from all leaves by a single edge; not both can be separated ($2$-cut), and not both can reach the same single phase. These two configurations remain open: [GAP-2a].

## 4. General Bridge: Theorem 3 (Two Ears)

**Theorem 3 (PROVED; relies on Lemma K).** If $c$ is even, $B$ is any bridge with cyclomatic number $\mu = |E(B)| - |V(B)| + 1$, and $c \ge 4\mu + 14$, then a cycle of length $\equiv c + 2 \pmod 4$ is obtained from $C$ using at most two disjoint ears. ($n = 2c - 2 + 2\mu$.)

*Proof.* Assume Rigid$(0)$ (otherwise one ear suffices). Let $T$ be a spanning tree of $B$, and let $T''$ be the smallest subtree of $T + \{u_i\}$ containing all leaves $u_i$; its internal vertices have degree $2$ or $3$. Paths in $T''$ are paths in $B$; let $d$ be distance in $T''$, $\chi$ a $2$-coloring of $T''$, and classes defined by $\chi + \text{label}$. Lemmas 3.1 and 3.2 of `proof-even-c-tree-bridge.md` (same class has $d(a, b) \equiv |a - b|$; the median-labeled vertex has even distance to the tree median) do not use degrees and carry over verbatim. Call $j$ **bad** if $N(j)$ has degree $2$ in $T''$.

*At most $2\mu$ bad labels:* The missing edge at $b_j$ either lies in $B - E(T)$ (one endpoint of a deleted edge) or enters a pruned subtree $R$ whose $r$ vertices carry no leaves, satisfying $3r = 2(r - 1) + 1 + (\text{deleted edge endpoints in } R)$, so $R$ contains $r + 1 \ge 2$ deleted edge endpoints. Distinct bad labels map to distinct endpoints; there are $2\mu$ endpoints in total. (A vertex $b$ carrying two leaves has its unique $B$-edge in $T''$, so it is not bad.)

*Private branch:* If $j \in X$ is good and non-extremal, $w = N(j)$, then both other components of $T'' - w$ contain labeled leaves; the proofs of Lemmas 3.3 and 3.4 of `proof-even-c-tree-bridge.md` carry over verbatim: one component $Q(j)$ contains no $X$-leaves, and the $Q(j)$ for distinct $j$ are pairwise disjoint.

*Types of $Q(j)$:* (1) $Q(j)$ is a single vertex $y$: $\{j, y\}$ is an odd-difference cherry. (2) $Q(j)$ contains a bad ($\bar{X}$-)leaf. (3) All leaves in $Q(j)$ are good and $Q(j)$ is not a single vertex: some leaf $y \in Q(j)$ has $N(y) \in Q(j)$ of degree $3$, and its component away from $w$ contains a labeled leaf, so $Q(j)$ has $\ge 2$ leaves. If some $y \in Q(j)$ is non-extremal in $\bar{X}$, applying Lemma 3.3 to $y$ shows the component inside $Q(j)$ has $\bar{X}$-leaves, so the $\bar{X}$-free side is the $w$-side and $\bar{X} \subset Q(j)$; otherwise $Q(j)$ contains both endpoints of $\bar{X}$. In either case $\min \bar{X} \in Q(j)$, so by disjointness there is at most ONE such $j$.

For the larger class $X$ ($|X| \ge c/2$), the number of odd cherries satisfies $K \ge |X| - 2 - (\text{bad in } X) - (\text{bad in } \bar{X}) - 1 \ge c/2 - 3 - 2\mu \ge 4$. Corollary 4.3 (Lemma K; valid for any bridge with four odd-cherry vertices) of `proof-even-c-tree-bridge.md` yields a two-ear witness. $\blacksquare$

**Corollary 3.2.** For $c$ even and $\mu = 1$: $c \ge 18$ follows from Theorem 3; for $c = 4 \dots 16$, a single ear already suffices (COMPUTATION: $\mu = 1$ bridge search in `proof-even-c-tree-bridge.md`; the $c = 17, 18$ search also found $0$ rigid labelings). For a single ear with $\mu = 1$ and $|Z|$ even, Theorem 1 covers all $c$.

For $\mu = 2$, $c \le 12$ is closed by the same search, $c \ge 22$ by Theorem 3, and $n = 2c + 2 \le 20$ is closed; the remaining range is $c = 14 \dots 20$ with $B$ non-bipartite.

## 5. Odd-Length Cycles: What Is Forced

**Local equation (PROVED).** Let $|Z| = k$ be odd, and consider two vertex-disjoint legs $(z_p \to a)$ and $(z_q \to b)$ of lengths $m, m'$ from gate to leaf (including the leaf edge). Exactly one of the two arcs $|p - q|$ and $k - |p - q|$, say $\ell$, satisfies $\ell + m + m' \equiv a - b \pmod 2$, and under Rigid$(0)$ it satisfies $\ell + m + m' \equiv |a - b| \pmod 4$. Thus EVERY disjoint pair of legs carries one equation, but no single pair contradicts itself alone (unlike the bipartite case, where both arcs enter the same equation).

**Proposition 4 (PROVED + COMPUTATION).** Let $B$ be unicyclic with $|Z|$ odd, satisfying Rigid$(0)$ (for either parity of $c$). Let $Q_p$ be the branch attached at $z_p \in Z$, with leaf set $L_p$. If $0 \notin L_p$ and $c - 1 \notin L_p$ (an "ordinary gate"), then $Q_p$ is one of: (type 1) a single leaf; (type 2) a single odd-difference cherry adjacent to $z_p$; (type 4) two odd cherries attached to a vertex adjacent to $z_p$. The number of consecutive ordinary gates is at most $5$; hence $k \le 11$ if $0$ and $c - 1$ lie at different gates, and $k \le 5$ if they lie at the same gate.

*Proof.* Suppose $|L_p| \ge 2$. If $b \in \{0, c - 1\}$ and $i, j \in L_p$ are in the same branch class (within-branch distance $\equiv i - j$), using the same arc to $b$ forces all three pairs to satisfy the local equation, so the median rule holds (the median-labeled leaf has even distance to the tree median of the triple).

For $j \in L_p$, let $w = N(j)$ and let $D_j$ be the other branch of $w$ away from $Z$. If $D_j$ contained some $i$ in the same class as $j$, then the triple $(i, j, c - 1)$ (if $i < j$) or $(0, j, i)$ (if $i > j$) would have $j$ as median label and $w$ as median vertex at distance $1$, a contradiction. Thus $D_j$ consists entirely of the opposite class; if $|D_j| \ge 2$, it would contain a cherry $\{y < y'\}$ of the same class, and $(0, y, y')$ gives the same contradiction. Hence every leaf lies in a mixed (odd-difference) cherry. For two cherries with parents $p, p'$ and median $\nu$ with $Z$: each cherry contains both classes; taking $x \in p, x' \in p'$ of the same class, $b = 0$ forces the smaller to have even distance to $\nu$ and $b = c - 1$ forces the larger to have even distance to $\nu$, so both $d(p, \nu)$ and $d(p', \nu)$ are odd.

If the vertex $u$ at distance $2$ from $p$ toward $Z$ lay inside the branch (degree $3$), then the side branch at $u$ cannot be a single leaf (if it were, its $D_j$ would be the adjacent branch containing $\ge 2$ leaves, contradicting that every leaf lies in a mixed cherry; hence the side branch contains at least one mixed cherry). Then $d(p, u) = 2$ would be even, a contradiction. Thus $p$ is either the root of the branch or adjacent to the root, yielding the three types.

*Run bound (COMPUTATION).* The constraints depend only on gate differences, $k \bmod 4$, the order of labels, and their residues $\bmod 4$: a finite system. For $N = 6$ consecutive ordinary gates there is no solution (even with sparse labels), for $k \equiv 1, 3 \pmod 4$: verified by two independent programs — the first backtracking in gate order (types 1, 2, 4), the second in label order (replacing type 4 by its forced sub-structure of a single cherry at depth $3$). Solutions exist at $N = 5$; in all of them at least four of the five gates are type 1 (the Petersen arrangement and its variants with one cherry gate). Rows with type 4 at $N = 4, 5$ were checked in the first program only; the non-existence at $N = 6$ was confirmed by both programs. $\blacksquare$

**Corollary (local).** For any bridge $B$ containing an odd cycle $Z \subset B$ of length $|Z| \ge 7$, if six consecutive vertices of $Z$ are adjacent directly to $C$, then there is a $D \equiv 0$ ear (same computation, type 1 only; no assumption on $0$ and $c - 1$ is needed).

## 6. Escaping Structures (Where the Obstruction Sits)

**[GAP-1] $c$ even, $B$ contains an odd cycle.** All three pillars of the bipartite proof fail here: phase is not global; for odd $k$, the two arcs of a leg pair have opposite parity so (I) fails; and the "differ by $1$ or $2$" paths of [LM] 4.3/4.4 can escape with difference $1$.

This escape is genuine, not an artifact: **if density (labels being $0 \dots c-1$) is dropped, rigid examples exist even for even $c$** ($G$ $3$-edge-connected, $|B| \le 9$, labels in $0 \dots c+3$):
- $c = 4, \mu = 1$: a triangle plus a mixed-cherry branch attached at one vertex: $B =$ `CV`, labeled gates (vertex:label) $0{:}1,\; 1{:}0,\; 1{:}5,\; 2{:}4$.
- $c = 4, \mu = 2$: $B =$ `EQjO`, $1{:}0,\; 2{:}2,\; 3{:}4,\; 4{:}6$. · $c = 6, \mu = 1$: $B =$ `ECpo`, $0{:}0,\; 1{:}5,\; 2{:}2,\; 2{:}9,\; 3{:}6,\; 4{:}7$.
- $c = 7$: `F?osW`; $c = 8, \mu = 1$: `G?aJCc`, $1{:}0,\; 1{:}1,\; 2{:}4,\; 2{:}5,\; 3{:}6,\; 3{:}9,\; 4{:}7,\; 5{:}11$.

With dense labels in the same range, only $c = 5, \mu = 1$ (two Petersen-type bridges) occurs. Thus any proof of [GAP-1] must use label density; Theorem 1 does not (except at $c \le 6$).

In the unicyclic case, the escaping structure has at most two LARGE branches carrying $0$ or $c - 1$, containing a long spine of nested mixed cherries ($F_m$-type), while the remaining ($\le 10$) gates of $Z$ are small. The periodic behavior of this spine with respect to $c$ ($c \to c + 8$ in $F_m$) was not closed; COMPUTATION: no examples for $c \le 18$.

**[GAP-2] $c$ odd.** (a) $B$ bipartite, all $G$-peripheral cycles $\equiv 2 \pmod 4$ (end of §3); (b) $B$ non-bipartite: partial theorems for odd-cycle bridges and $2$-connected bridges were attempted and NOT PROVED.

No dense-labeled counterexample is known in either gap (exhaustive enumeration for $n \le 20$ and bridge-first search; see `proof-even-c-tree-bridge.md` §8).

## 7. Transfer of Tree Lemmas to $B - f$

Transfer of the tree lemmas from `proof-even-c-tree-bridge.md` to a general bridge:
- Lemmas 3.1, 3.2, 3.7: hold verbatim (degrees are not used).
- Lemmas 3.3, 3.4: hold verbatim whenever $N(j)$ has degree $3$ in the spanning tree.
- Lemma 3.5: holds verbatim whenever $Q(j)$ contains no bad leaf.
- Lemma 3.6: becomes $K \ge c/2 - 3 - 2\mu$ (Theorem 3).
- Lemma 4.1 and Lemma K: already hold for every bridge.

---

*Note:* This clean public edition integrates directly into the proof the one small gap repair (Theorem 1 Step 1, $k \equiv 2 \pmod 4$, justification of $w \in M_\varepsilon$ in the purity of $R$) and four minor editorial fixes (Step 1 $4 \mid k$ middle case $\bar{P} \ne \emptyset$; Theorem 2 $x \ne u_i$; Theorem 3 definition $\mu = |E(B)| - |V(B)| + 1$; Proposition 4 side branch cannot be a single leaf) identified in the corresponding audit (`audit-bipartite-bridge-with-cycle.md`).
