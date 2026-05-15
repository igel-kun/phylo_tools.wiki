# Phylogenetic Diversity Toolkit

A command-line toolkit for computing and optimizing diversity measures on phylogenetic trees, phylogenetic networks, and feature matrices.

The toolkit supports:

- classical phylogenetic diversity on trees,
- diversity measures on phylogenetic networks,
- switching-based and LSA-tree-based summaries,
- Fair Proportion and Shapley-style indices,
- exact optimization of taxon subsets,
- feature diversity optimization,
- dynamic-programming based algorithms for several problem variants.

The implementation is research-oriented and accompanies several recent papers on diversity measures for phylogenetic networks.

---

# Input Formats

## Networks

Networks are in [extended newick](https://github.com/igel-kun/phylo_tools/wiki/Extended-Newick-Format) format.

### Program Specific Edge Data

Edges may carry:

- a branch length / edge weight,
- optionally an inheritance probability.

Syntax:

```text
:weight::inheritance_probability
```

Defaults:

- missing weights default to `0`
- missing inheritance probabilities default to `1`

Example:

```text
((a,b):0.5::0.12,c:0.1);
```

- edge weight of the edge above the cherry `(a,b)` = `0.5`
- edge weight of the edge above the leaf `c` = `0.1`
- all other edge weights are `0`
- inheritance probability of that edge = `0.12`
- all other inheritance probabilities are `1`


## Feature Matrix Format

Using `-f`, the input file is interpreted as a feature matrix instead of a phylogenetic network.

### Format

- one taxon per line,
- whitespace-separated columns,
- column 1: taxon label,
- column 2: ignored/reserved,
- columns 3+: feature values.

Example:

```text
taxon1  x  1 0 2.5
taxon2  x  0 1 1.7
taxon3  x  1 1 0
```

Feature values are floating-point numbers.
The feature diversity of a set of features is the sum over all features of the maximum value of that feature occuring in the set.
Thus, both binary and weighted features are supported.

---

# Command-Line Overview

## General Flags

| Flag | Meaning |
|---|---|
| [`-v`](#general-flags) | Verbose output |
| [`-h`](#general-flags) | Print help |
| [`-f`](#feature-diversity) | Feature-diversity mode |
| [`-s`](#examples-singleton-scores) | Compute singleton scores |
| [`-l`](#examples-given-leaf-set) | Evaluate a specified leaf set |
| [`-S`](#optimization) | Return multiple optimal solutions |
| [`-g`](#optimization) | Greedy heuristic |
| [`-c`](#optimization) | Use optimized implementations |
| [`-cv`](#optimization) | Verify against brute force |
| [`-si`](#current-status) | Shapley-index modifier (experimental) |
| [`-ms`](#current-status) | Modified Shapley index (experimental) |

---

# Direct Network Diversity Scores

| Flag | Description |
|---|---|
| [`-nd`](#network-diversity--nd) | Network Diversity |
| [`-nf`](#network-fair-proportion--nf) | Network Fair Proportion |
| [`-ns`](#subnet-diversity--ns) | Subnet Diversity |

---

# Tree-Extraction Based Scores

The general syntax is:

```bash
-t score,summarize,extract
```

Example:

```bash
-t 1,1,2
```

Meaning:

- score = Tree Diversity,
- summarize = weighted average,
- extract = switching trees.

Detailed explanations of all modes are given in:

- [Overview](#overview)
- [All 12 Tree-Based Modes](#all-12-tree-based-modes)

---

# Diversity Measures

## Network Diversity (`-nd`)

Network Diversity is a phylogenetic diversity measure defined directly on phylogenetic networks.

Informally:

- each edge contributes according to its branch length,
- weighted by the probability that a feature arising on that edge survives in at least one selected taxon.

Inheritance probabilities on reticulation edges are explicitly taken into account.

Reference:

- van Iersel et al. (2025)

---

## Network Fair Proportion (`-nf`)

A network generalization of the classical Fair Proportion index known from phylogenetic trees.

This measure distributes edge contributions among descendant taxa while accounting for reticulation structure.

---

## Subnet Diversity (`-ns`)

Subnet Diversity is the sum of the branch lengths of all edges that can reach at least one selected taxon.

Equivalently:

- consider the ancestral subnet induced by the selected taxa,
- sum all edge weights in that subnet.

Unlike Network Diversity, no inheritance probabilities are used.

---

## Tree-Extraction Framework

### Overview

Many diversity concepts are naturally defined on trees rather than networks.

This toolkit therefore supports a general framework:

1. extract one or more trees from the network,
2. compute a classical tree diversity score,
3. summarize the obtained values.

This is controlled via:

```bash
-t score,summarize,extract
```

The three components independently determine:

| Component | Meaning |
|---|---|
| `score` | Which diversity measure is computed on trees |
| `summarize` | How values over multiple trees are aggregated |
| `extract` | Which trees are extracted from the network |

This yields \(3 \times 2 \times 2 = 12\) possible modes.

---

### Tree Scores

#### `score = 1`: Tree Diversity

Classical phylogenetic diversity as defined for rooted phylogenetic trees.

References:

- Pardi & Goldman (2005)
- Steel (2005)

---

#### `score = 2`: Fair Proportion

The Fair Proportion index on trees.

This distributes edge lengths among descendant taxa.

---

#### `score = 3`: Shapley

The Shapley value associated with phylogenetic diversity.

Currently only partially implemented.

---

### Summarization Methods

#### `summarize = 1`: Weighted Average

Compute the expected value over all extracted trees.

For switching trees, this means:

- enumerate switchings,
- weight each by its probability,
- compute the expectation of the selected diversity score.

For LSA trees:

- edge lengths become expected path lengths in the network.

---

#### `summarize = 2`: Maximum Likelihood

Use only the single most likely representation.

For switching trees:

- choose the most probable switching.

For LSA trees:

- use maximum-likelihood paths for edge lengths.

---

### Extraction Methods

#### `extract = 1`: Lowest Stable Ancestor (LSA) Tree

The network is transformed into a canonical tree structure using dominator relationships.

The topology of the LSA tree is unique.

However, edge lengths must still be derived from paths in the original network:

- either expected path lengths,
- or maximum-likelihood path lengths.

---

#### `extract = 2`: Switching Trees

A switching tree is obtained by resolving each reticulation node into one incoming edge.

A network may contain many switchings.

These switchings naturally induce a probability distribution via inheritance probabilities.

---

## All 12 Tree-Based Modes

<table border="1" style="border-collapse: collapse; width: 100%; text-align: left;">
  <tbody>
    <tr>
      <th colspan="2" style="background-color: #f2f2f2; padding: 8px;">Tree Diversity</th>
    </tr>
    <tr>
      <td style="padding: 8px; width: 15%;"><code>1,1,1</code></td>
      <td style="padding: 8px;">Tree Diversity on the LSA tree using expected path lengths</td>
    </tr>
    <tr>
      <td style="padding: 8px;"><code>1,1,2</code></td>
      <td style="padding: 8px;">Expected Tree Diversity over all switching trees, i.e. E[Tree Diversity] over the switching distribution</td>
    </tr>
    <tr>
      <td style="padding: 8px;"><code>1,2,1</code></td>
      <td style="padding: 8px;">Tree Diversity on the LSA tree using maximum-likelihood path lengths</td>
    </tr>
    <tr>
      <td style="padding: 8px;"><code>1,2,2</code></td>
      <td style="padding: 8px;">Tree Diversity on the single most likely switching tree</td>
    </tr>

    <tr>
      <th colspan="2" style="background-color: #f2f2f2; padding: 8px;">Fair Proportion</th>
    </tr>
    <tr>
      <td style="padding: 8px;"><code>2,1,1</code></td>
      <td style="padding: 8px;">Fair Proportion on the LSA tree using expected path lengths</td>
    </tr>
    <tr>
      <td style="padding: 8px;"><code>2,1,2</code></td>
      <td style="padding: 8px;">Expected Fair Proportion over all switching trees</td>
    </tr>
    <tr>
      <td style="padding: 8px;"><code>2,2,1</code></td>
      <td style="padding: 8px;">Fair Proportion on the LSA tree using maximum-likelihood path lengths</td>
    </tr>
    <tr>
      <td style="padding: 8px;"><code>2,2,2</code></td>
      <td style="padding: 8px;">Fair Proportion on the most likely switching tree</td>
    </tr>

    <tr>
      <th colspan="2" style="background-color: #f2f2f2; padding: 8px;">Shapley (= Fair Proportion for singletons)</th>
    </tr>
    <tr>
      <td style="padding: 8px;"><code>3,1,1</code></td>
      <td style="padding: 8px;">Shapley value on the LSA tree using expected path lengths (Currently experimental)</td>
    </tr>
    <tr>
      <td style="padding: 8px;"><code>3,1,2</code></td>
      <td style="padding: 8px;">Expected Shapley value over all switching trees (Currently experimental)</td>
    </tr>
    <tr>
      <td style="padding: 8px;"><code>3,2,1</code></td>
      <td style="padding: 8px;">Shapley value on the LSA tree using maximum-likelihood path lengths (Currently experimental)</td>
    </tr>
    <tr>
      <td style="padding: 8px;"><code>3,2,2</code></td>
      <td style="padding: 8px;">Shapley value on the most likely switching tree (Currently experimental)</td>
    </tr>
  </tbody>
</table>

---

# Feature Diversity

Feature-diversity mode is enabled via:

```bash
-f
```

In this mode, the input is interpreted as a feature matrix instead of a phylogenetic network.

For a selected taxon set \(S\), the diversity score is:

\[
\sum_f \max_{x \in S} f(x)
\]

That is:

- for each feature,
- take the maximal feature value among selected taxa,
- then sum over all features.

---

# Optimization

The toolkit supports several optimization modes.

## Exact Optimization

By default, optimization is exact.

Example:

```bash
./diversity -nd network.nw 5
```

This computes a size-5 taxon set maximizing the selected diversity score.

---

## Relative Set Sizes

Appending `%` interprets the value relative to the number of taxa.

Example:

```bash
./diversity -nd network.nw 25%
```

---

## Multiple Solutions

Use:

```bash
-S k
```

to request the top `k` solutions.

---

## Greedy Heuristic

The `-g` flag switches to iterative greedy selection.

This mode is currently only partially implemented.

---

## Optimized Algorithms

The `-c` flag enables specialized algorithms where available.

Examples include:

- dynamic programming over network level,
- switching-based optimization algorithms,
- specialized implementations for expected diversity computations.

---

## Verification Mode

The `-cv` flag verifies optimized computations against brute-force implementations.

This is mainly useful for debugging and validation.

---

# Examples

# Examples: Given Leaf Set

```bash
./diversity -nd -l l7,l10,t9 network.nw
```

Output:

```text
reading network...
computing diversity score of leaves [l7 l10 t9]
(0ms)
score = 8
```

---

# Examples: Singleton Scores

```bash
./diversity -nd -s network.nw
```

Output:

```text
reading network...
l24:   5.24042
l23:   5.24042
l14:   5.24042
l8:    4.01193
l13:   4.65077
```

---

# Examples: Optimization

```bash
./diversity -t 1,1,2 network.nw 30%
```

Output:

```text
reading network...
computing optimal diversity score obtainable with 5 leaves
(0ms)
solution with diversity 7.23: [l24 l23 l14 l8 l13]
```

---

# Algorithmic Notes

The toolkit intentionally separates:

- diversity definitions,
- extraction models,
- summarization models,
- optimization strategies.

This modular architecture allows many diversity notions to be compared within a unified framework.

Internally, the implementation includes:

- dynamic programming algorithms,
- dominator-tree constructions,
- exact optimization procedures,
- switching enumeration methods,
- probabilistic path computations.

The exact algorithm used depends on the selected diversity measure and optimization mode.

---

# References

## Papers

### Classical Phylogenetic Diversity

- Pardi, F. & Goldman, N. (2005)  
  *Species choice for comparative genomics: being greedy works.*  
  https://doi.org/10.1371/journal.pgen.0010071

- Steel, M. (2005)  
  *Phylogenetic diversity and the greedy algorithm.*  
  https://doi.org/10.1080/10635150590947023

---

### Fair Proportion / Shapley

- Fuchs, M. & Jin, E. Y. (2015)  
  *Equality of Shapley value and Fair Proportion Index in phylogenetic trees.*  
  https://doi.org/10.1007/s00285-014-0853-0

---

### Phylogenetic Networks

- Faller, B. & Wu, T. (2018)  
  *Ancestral recombination graphs, tree-based networks, and their applications.*  
  https://doi.org/10.1016/j.mbs.2018.02.005

- van Iersel et al. (2025a)  
  *Network Diversity.*  
  To appear in Proc. RECOMB-CG 2025.

- van Iersel et al. (2025b)  
  *Optimization problems for phylogenetic diversity on networks.*  
  https://doi.org/10.4230/LIPIcs.WABI.2025.15

---

# Current Status

The toolkit is actively evolving.

Currently incomplete or experimental:

- `-si`
- `-ms`
- parts of the Shapley framework,
- greedy optimization (`-g`).

Additional diversity measures and optimization algorithms are planned.

---

# Citation

If you use this software in academic work, please cite the relevant papers listed above.

A dedicated software citation entry can be added once the project receives a stable release or DOI.

---

# License

Add your preferred license information here.

Examples:

- GPLv3
- MIT
- BSD-3-Clause

---

# Authors

Add author and affiliation information here.

---

# Acknowledgements

Add collaborators, funding agencies, and related projects here.