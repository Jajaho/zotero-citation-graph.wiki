| Author | Date | Software version | Document revision | Source revision |
|---|---|---|---|---|
| Jakob Holz | 27 November 2026 | Citation Graph for Zotero [v0.78.4](https://github.com/Jajaho/zotero-citation-graph/releases/tag/v0.78.4) | 1 | [`ccf891a`](https://github.com/Jajaho/zotero-citation-graph/tree/v0.78.4) (tag `v0.78.4`) |

*This page describes the implementation in the version above. Later versions may differ; see the [revision history](#revision-history).*

The **Subfield** facet (*Colour by → Subfield*, the `subfield:` filter, and the subfield counts in the gap list) groups the papers of a graph by the literature they cite. No subfield is assigned by hand, and none is taken from Zotero's collections, tags or an external classification. Instead, the plugin computes the subfields in three stages:

1. **Bibliographic coupling.** Pairs of papers are weighted by how much of their reference lists they share.
2. **Community detection.** The weighted graph is partitioned with the Louvain method.
3. **Labelling.** Each community is named after title terms that characterise it.

All three stages run locally, with no network access. The implementation is in [`addon/content/graphCluster.js`](https://github.com/Jajaho/zotero-citation-graph/blob/v0.78.4/addon/content/graphCluster.js) and its caller, `clusters()` in [`addon/content/graph.js`](https://github.com/Jajaho/zotero-citation-graph/blob/v0.78.4/addon/content/graph.js).

## Input

Let $`H`$ be the set of papers the graph was built from: the collection's items, or the selected items. Outside references are never members of $`H`$. Let $`E`$ be the set of citation edges that are currently **believed**: every edge the build found whose confidence is at least the *Min confidence* threshold and which at least one enabled strategy found.

The partition is computed over all of $`H`$, not over the nodes the active filters leave visible. Filtering the graph therefore never re-partitions or recolours the remaining nodes. It is recomputed only when $`E`$ changes, that is, when the confidence threshold moves or a strategy is switched on or off.

## Stage 1: Bibliographic coupling

**Reference sets.** For each paper $`p \in H`$, its reference set is

```math
R(p) = \{\, x \;:\; (p \to x) \in E,\ x \neq p \,\}.
```

Here $`x`$ may be a paper in $`H`$ or an outside reference. Duplicate edges are counted once. For any cited work $`x`$, the set of papers in $`H`$ that cite it is

```math
C(x) = \{\, p \in H \;:\; x \in R(p) \,\}.
```

**Background references.** Let $`N = |\{\, p \in H : R(p) \neq \emptyset \,\}|`$ be the number of papers with a non-empty reference list. Papers whose PDF yielded no references are excluded from $`N`$, because counting them would make every reference appear rarer than it is. A reference is treated as *background* if it is cited by more than

```math
\kappa = \max\!\left(3,\ \left\lfloor 0.5\, N \right\rfloor\right)
```

papers. Background references do not contribute to coupling. A small number of works are cited across an entire field, and counting them would merge the whole collection into a single community. The floor of 3 prevents the rule from discarding ordinary agreement in small collections.

**Pair weights.** For two distinct papers $`p, q`$, the shared, non-background references are

```math
S(p, q) = \{\, x \in R(p) \cap R(q) \;:\; |C(x)| \le \kappa \,\},
```

and the weight of the pair is

```math
w(p, q) \;=\; \frac{|S(p, q)|}{\sqrt{|R(p)|\,|R(q)|}} \;+\; \delta \cdot d(p, q), \qquad \delta = 0.5,
```

where $`d(p, q) = 1`$ if $`p`$ cites $`q`$ or $`q`$ cites $`p`$ in $`E`$, and $`d(p, q) = 0`$ otherwise. The first term is defined as $`0`$ when $`|R(p)|\,|R(q)| = 0`$.

- **Salton cosine.** The first term is Salton's cosine. Normalising by the sizes of the two reference lists prevents a paper with a long bibliography from coupling strongly to every other paper. The denominator uses the full reference sets, background references included.
- **Direct citation.** The second term adds direct citation, which coupling alone ignores: $`p`$ citing $`q`$ does not make them share a reference. A value of $`\delta = 0.5`$ places one direct citation between "shares most of its bibliography" (cosine near 1) and "unrelated". Mutual citation counts once.
- **Papers without a reference list.** Because of the citation term, a paper whose own reference list could not be read can still be placed, provided another paper in $`H`$ cites it.

The result is an undirected weighted graph $`G = (V, w)`$ whose vertex set $`V \subseteq H`$ contains every paper with at least one positive weight.

## Stage 2: Community detection

$`G`$ is partitioned with the **Louvain method** [Blondel et al. 2008], which greedily maximises the modularity

```math
Q_\gamma(\mathcal{P}) \;=\; \sum_{c \in \mathcal{P}} \left[\, \frac{W_c}{m} \;-\; \gamma \left( \frac{K_c}{2m} \right)^{\!2} \,\right], \qquad \gamma = 1,
```

where:
- $`m = \sum_{\{p,q\}} w(p,q)`$ is the total edge weight;
- $`W_c`$ is the total weight of the pairs inside community $`c`$;
- $`K_c = \sum_{v \in c} k_v`$ is the sum of the weighted degrees $`k_v = \sum_u w(v,u)`$ of its members;
- $`\gamma`$ is the resolution parameter. $`\gamma = 1`$ is standard modularity, and larger values would split more finely.

**Local moving.** Each vertex $`v`$ is visited in turn and moved to the neighbouring community $`c`$ that maximises

```math
k_{v,c} \;-\; \gamma\, \frac{\Sigma_c\, k_v}{2m},
```

where $`k_{v,c}`$ is the weight from $`v`$ to the members of $`c`$, and $`\Sigma_c`$ is the total degree of $`c`$ with $`v`$ removed. Sweeps repeat until no vertex moves, up to 40 sweeps per level.

**Aggregation.** Each community is then collapsed into a single vertex, with its internal weight kept as a self-loop. Local moving is repeated on the aggregated graph, for up to 20 levels, until a level produces no further merges.

**Determinism.** The procedure is fully deterministic:
- vertices are visited in sorted key order;
- candidate communities are considered in ascending order;
- a vertex moves only on a strict improvement (by more than $`10^{-12}`$).

Identical input therefore always yields the identical partition, so the graph is not recoloured between two builds of the same data.

**Unassigned papers.** Papers in $`H \setminus V`$ share no reference with, and have no citation to or from, any other paper. They are not placed in any subfield and appear as **(No subfield)**.

**Quality.** The legend's tooltip reports the number of subfields and $`Q`$. As a rule of thumb, a modularity below about $`0.3`$ indicates that the partition reflects the algorithm more than the structure of the literature. This is common in small collections, or in collections with few readable reference lists.

## Stage 3: Labelling

Each community is named after terms from its members' titles.

**Terms.** A title is converted to lower case and split at every character that is neither a Unicode letter nor a digit. A token is discarded if it:
- has fewer than three characters;
- consists only of digits; or
- appears on a list of function words and generic academic vocabulary ("using", "towards", "approach", "model", and so on).

The term set $`T(p)`$ of a paper contains its retained tokens and every pair of *adjacent* retained tokens. A discarded token breaks adjacency.

**Scores.** Let:
- $`M_c`$ be the members of community $`c`$, and $`n_c = |M_c|`$;
- $`D = |V|`$ be the number of clustered papers;
- $`f_c(t) = |\{\, p \in M_c : t \in T(p) \,\}|`$ be the number of members whose title contains term $`t`$;
- $`\mathrm{df}(t) = |\{\, p \in V : t \in T(p) \,\}|`$ be the number of clustered papers whose title contains $`t`$.

The score of term $`t`$ for community $`c`$ is

```math
\mathrm{score}_c(t) \;=\; \frac{f_c(t)}{n_c} \cdot \ln\!\left( 1 + \frac{D}{\mathrm{df}(t)} \right).
```

The first factor is the share of members that use the term, and the second is an inverse document frequency. A high score thus requires a term to be common inside the community and uncommon outside it. In a community with $`n_c \ge 4`$, a term must occur in at least two titles; otherwise it describes one paper rather than the community.

**Label.**
- **Ranking.** Terms are ranked by score. Ties go to word pairs over single words, then to alphabetical order.
- **Selection.** The label consists of the two highest-ranked terms that share no word, joined by " / ", for example `error correction / surface codes`.
- **Fallback.** A community with no eligible term is labelled *Subfield k*, where $`k`$ is its rank by size.
- **Collisions.** If two communities would receive the same label, the later one is extended by its next eligible term, or numbered if no such term exists. Communities are labelled in decreasing order of size.

**Colour.** Colours are assigned to the labels, not to community numbers. Labels are ordered by the number of papers they cover. Each label takes the colour of Zotero's ten-colour palette at the index given by a string hash of the label, or the next free colour if that one is already taken. A subfield therefore keeps its colour across rebuilds as long as its label, and the labels competing with it for colours, stay the same.

## Interpretation and limitations

- **Subfields are relative to the graph.** The same paper may belong to different subfields in graphs of different collections, because both $`\kappa`$ and the competing communities depend on $`H`$.
- **Coverage depends on the reference lists.** Coupling needs references. Papers whose PDF has no text layer, or whose references none of the enabled strategies can read, can only be placed through direct citations. Raising *Min confidence* or disabling strategies removes edges and can leave more papers unassigned.
- **Outside references are not assigned a subfield.** They enter only as the shared works in $`S(p, q)`$. Placing an outside reference $`x`$ by coupling would require its own reference list $`R(x)`$, which the graph does not have. Extending the facet to outside references using $`C(x)`$ (co-citation) is discussed in [#28](https://github.com/Jajaho/zotero-citation-graph/issues/28).

## References

- V. D. Blondel, J.-L. Guillaume, R. Lambiotte, E. Lefebvre. *Fast unfolding of communities in large networks.* J. Stat. Mech. (2008) P10008. [doi:10.1088/1742-5468/2008/10/P10008](https://doi.org/10.1088/1742-5468/2008/10/P10008)
- M. M. Kessler. *Bibliographic coupling between scientific papers.* American Documentation 14 (1963) 10–25. [doi:10.1002/asi.5090140103](https://doi.org/10.1002/asi.5090140103)
- G. Salton, M. J. McGill. *Introduction to Modern Information Retrieval.* McGraw-Hill, 1983.

## Revision history

| Revision | Date | Software version | Changes |
|---|---|---|---|
| 1 | 27 November 2026 | v0.78.4 | First version. |
