# Cycles of length 0 and 2 (mod 4) through a prescribed edge of a 3-connected cubic graph

Working notes, 25 December 2026. Alp Albayrak (AlpLab), with AI agents.

**Status.** Unrefereed working notes, posted to record the statements and their date. The proofs and programs
summarized here were written by AI agents (large language models) working under A. Albayrak's direction. Each proof
was then re-derived line by line by a separate AI agent instructed to refute it, with independently written test
programs. No human has checked the proofs. Several steps are computer-assisted (finite enumerations), and these are
flagged below. We did not find the non-bipartite statements in the sources we searched (arXiv, GitHub, Zenodo; the
search was not exhaustive) and we claim nothing beyond that.

## Setting

Let G be a 3-connected cubic graph and e = st an edge. A cycle C through e is *peripheral* if it is induced and
G − V(C) is connected; by a theorem of Tutte every edge of a 3-connected graph lies on at least two such cycles.
Write c = |C|, C − e = u_0 u_1 … u_{c−1}, and B = G − V(C) (the *bridge*). Every u_i has exactly one neighbour b_i
in B. Put μ = |E(B)| − |V(B)| + 1, so n = 2c − 2 + 2μ and B is a tree exactly when μ = 0.

An *ear* is a path R in B from b_i to b_j with i < j; put D(R) = |R| − (j − i). Replacing the segment u_i … u_j of C
by u_i b_i R b_j u_j gives a cycle through e of length c + 2 + D(R). Two vertex-disjoint ears give a cycle through e
of length c + 4 + D_1 + D_2 when they are in serial position (j_1 < i_2), and of length
c + 4 + D_1 + D_2 + 2(j_1 − i_2) when they cross (i_1 < i_2 < j_1 < j_2).

## The question

**Conjecture.** Let G ≠ K_4 be a 3-connected cubic graph. Every edge of G lies on a cycle of length ≡ 0 (mod 4) and
on a cycle of length ≡ 2 (mod 4).

**Ear form (PE2).** For every peripheral cycle C through e, both residues are attained by cycles obtained from C by
at most two ears.

For bipartite G the conjecture is known: every edge lies on two cycles whose lengths differ by exactly 2. This follows
from the remark after the proof of Theorem 1.2 in Liu–Ma, *Cycle lengths and minimum degree of graphs* (JCTB 128
(2018); arXiv:1508.07912), and from Theorem 4.3 of Lyngsie–Merker, *Cycle lengths modulo k in large 3-connected cubic
graphs* (Adv. Comb. 2021:3; arXiv:1904.05076). The results below concern graphs G that need not be bipartite.

## Results

Throughout, G ≠ K_4 is 3-connected cubic, C is a peripheral cycle through e, and B = G − V(C).

**Theorem 1 (bipartite bridge).** If B is bipartite, then e lies on cycles of length ≡ 0 and ≡ 2 (mod 4), each
obtained from C by at most two ears. In detail:

- (a) c even, B a tree: two ears suffice. *Computer-assisted: the proof reduces to a finite abstract count, plus an
  exhaustive check for c ≤ 12.*
- (b) c even, B bipartite with a cycle: there is a single ear with D ≡ 0 (mod 4). *Uses Lyngsie–Merker, Theorems 4.3
  and 4.4, as black boxes.*
- (c) c odd, B a tree: two ears suffice. *Computer-assisted: finite abstract enumeration for c ≥ 19, exhaustive
  check for c ≤ 17.*
- (d) c odd, B bipartite with a cycle: there are single ears with D ≡ 1 and with D ≡ 3 (mod 4). *By hand.*

**Theorem 2 (bridge with one cycle).** If μ = 1, the same conclusion holds. For odd c single ears suffice (by hand).
For even c: Theorem 1(b) when the cycle of B is even, Theorem 3 when c ≥ 18, and a computer check for c ≤ 16.

**Theorem 3.** If c is even and c ≥ 4μ + 14, two ears suffice, for every bridge. *Rests on the finite count of
Theorem 1(a).*

**Single ears are not enough for trees.** For even c the family F_m (c = 2m + 2, m ≡ 0 mod 4; smallest member n = 18)
and for every odd c ≥ 5 the family TL_c (smallest member n = 8) are tree bridges in which no single ear gives the
missing residue; two ears do.

## Computations

- All 3-connected cubic graphs with 6 ≤ n ≤ 20 and all pairs (e, C): 157,477,220 pairs, and (PE2) holds for each.
  For n ≤ 18 the full table was reproduced by a second, independently written program.
- n = 22 and n = 24: a bridge-first exhaustive search shows that one ear suffices whenever B contains a cycle; the
  tree bridges (c = 12 and c = 13) are covered by the exhaustive checks of Theorem 1(a) and 1(c). So (PE2), and with it
  the conjecture, has been verified by computer for all 3-connected cubic graphs on at most 24 vertices. The
  n = 22, 24 search rests in part on a single program.

## What is open

The cases of (PE2) covered neither by a proof nor by a finite check are those where B is not bipartite and either

- c is odd and μ ≥ 2, or
- c is even, μ ≥ 3 and c ≤ 4μ + 12.

For c even and μ = 2 the cases c ≤ 20 were checked by two programs and c ≥ 22 is Theorem 3. The first uncovered even
cases are μ = 3 with c ∈ {20, 22, 24}. The statements fail if some vertices of C have no neighbour in B (the analogous
configurations with gaps have counterexamples), so any proof has to use that C is induced in a cubic graph.

## Files

`proofs/tr/` holds the four proof files and the four audit reports in the original Turkish, cleaned of internal paths
and names, with the repairs from the audits worked into the text. `proofs/en/` holds English translations. Both were
prepared by an AI agent on 25 December 2026 and added here on 31 December 2026. The translations have not been
compared line by line with the Turkish by anyone else; where they differ, the Turkish text governs.

`COMMITMENTS.sha256` lists the SHA-256 digests of the eight internal files as they stood on 25 December 2026. The
cleaned files have different digests. Two things to know when reading them together: the even-c tree-bridge proof
gained dated additions after the commitment, and its audit report covers Sections 1 and 3 to 5 of two earlier drafts,
not Section 2 and not the later additions. Each audit file states its own scope.

## Licence

Text © 2026 Alp Albayrak, CC BY 4.0. Corrections are welcome through the issue tracker.
