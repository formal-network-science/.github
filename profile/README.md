# Formal network science

Lean 4 formalizations of papers in network science, on top of Mathlib. Each paper is formalized with
the [formalize-math-paper](https://github.com/vltanh/formalize-math-paper) skill: its results are
proved by the paper's own arguments, and an audit reports its errors and gaps.

The collection is rooted at
[lean4-netsci](https://github.com/formal-network-science/lean4-netsci), which holds the library
`NetworkScience` that every repository shares, the registry of the repositories, the conventions
and the tools. Its README shows the tree of the hubs. A hub holds a library for what its papers
share and the catalog of the papers it covers, and its README has the checklist of those papers,
with their repositories. The site
[formal-network-science.github.io](https://formal-network-science.github.io/) draws the whole tree,
with a card for each entry of the catalogs.

The hubs of inference, on inferring the structure of networks:

- [lean4-netsci-community-detection](https://github.com/formal-network-science/lean4-netsci-community-detection):
  community detection, with the papers on the stochastic block model in
  [lean4-sbm](https://github.com/formal-network-science/lean4-sbm).

The hubs of theory:

- [lean4-netsci-network-generation](https://github.com/formal-network-science/lean4-netsci-network-generation):
  network generation.

Maintainer: The-Anh Vu-Le.
