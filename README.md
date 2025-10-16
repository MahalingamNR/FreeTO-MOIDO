MOIDO — Multi Objective Integrated Design Optimization for Manufacturable Topology Optimization in FreeTO

MOIDO is a plug-in style extension to FreeTO that embeds manufacturability and robustness directly in topology optimization. The formulation augments SIMP compliance with

1. Curvature-based stress regularization for smooth load paths,

2. Overhang-aware manufacturability with a tanh penalty and entropy regularizer for coherent, printable regions,

3. Connectivity penalty to suppress islands and enforce build-plate reachability,

4. Recyclability score placeholder for sustainability-aware design.

Implementation uses standard FreeTO density filtering and OC updates, combining normalized sensitivities from all terms for stable convergence.
