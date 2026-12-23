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
[formal-network-science.vltanh.me](https://formal-network-science.vltanh.me/) draws the whole tree,
with a card for each entry of the catalogs.

The hubs of methods, one for each task that methods perform on networks:

- [lean4-netsci-community-detection](https://github.com/formal-network-science/lean4-netsci-community-detection):
  community detection, with the papers on the stochastic block model of graph-tool in
  [lean4-sbm](https://github.com/formal-network-science/lean4-sbm);
- [lean4-netsci-network-generation](https://github.com/formal-network-science/lean4-netsci-network-generation):
  network generation;
- [lean4-netsci-centrality](https://github.com/formal-network-science/lean4-netsci-centrality):
  centrality and ranking;
- [lean4-netsci-representation-learning](https://github.com/formal-network-science/lean4-netsci-representation-learning):
  representation learning on graphs;
- [lean4-netsci-alignment](https://github.com/formal-network-science/lean4-netsci-alignment):
  network alignment and comparison;
- [lean4-netsci-reconstruction](https://github.com/formal-network-science/lean4-netsci-reconstruction):
  network reconstruction and link prediction;
- [lean4-netsci-anomaly-detection](https://github.com/formal-network-science/lean4-netsci-anomaly-detection):
  anomaly detection in networks;
- [lean4-netsci-connectivity](https://github.com/formal-network-science/lean4-netsci-connectivity):
  connectivity optimization;
- [lean4-netsci-dense-subgraphs](https://github.com/formal-network-science/lean4-netsci-dense-subgraphs):
  dense subgraphs;
- [lean4-netsci-sampling](https://github.com/formal-network-science/lean4-netsci-sampling):
  sampling and estimation in networks;
- [lean4-netsci-reduction](https://github.com/formal-network-science/lean4-netsci-reduction):
  network reduction;
- [lean4-netsci-signed-networks](https://github.com/formal-network-science/lean4-netsci-signed-networks):
  signed networks.

The hubs of theory, one for each kind of general result:

- [lean4-netsci-graph-theory](https://github.com/formal-network-science/lean4-netsci-graph-theory):
  graph theory;
- [lean4-netsci-random-graphs](https://github.com/formal-network-science/lean4-netsci-random-graphs):
  random graphs;
- [lean4-netsci-spectral](https://github.com/formal-network-science/lean4-netsci-spectral):
  spectral graph theory;
- [lean4-netsci-statistics](https://github.com/formal-network-science/lean4-netsci-statistics):
  the statistics of networks.

Maintainer: The-Anh Vu-Le.
