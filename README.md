# Graph Coarsening and Learning-Guided Optimization for CVRP

This project investigates graph coarsening for the Capacitated Vehicle Routing Problem (CVRP), combining geometric graph reduction, classical and QUBO-based optimization, learned edge ranking, and fine-level route reconstruction. It begins with a paper-style coarsening and inflation pipeline and extends it through comparative experiments with modified coarsening rules, graph neural networks (GNNs), and cross-cluster optimization.

The implementation and experiments are contained in a single [Jupyter notebook](CVRP_Graph_Coarsening_Final_Polished.ipynb), accompanied by benchmark data, exported numerical results, and figures.

## Methodology

1. Load Christofides CVRP instances and construct Euclidean graphs and distance matrices.
2. Reduce graph size using geometric pair merging, retaining aggregate demand and merge history.
3. Compare distance-driven coarsening with capacity-aware, depot-aware, route-impact-aware and adaptive variants, as well as facility-location and learned coarsening baselines.
4. Optimize the reduced problem using classical, metaheuristic, hybrid and QUBO-based solver approaches, subject to size-dependent solver limits.
5. Inflate routes to the original customer level and evaluate cost, capacity feasibility and customer coverage.
6. Train a PyTorch GATv2-style edge ranker with pairwise ranking supervision; compare greedy and stochastic learned merging.
7. Refine routes using cross-cluster variable neighborhood search (VNS) and evaluate the effect of expanded teacher supervision, equal-cardinality controls, ablation and multiple random seeds.

The QUBO demonstration uses PyQUBO and D-Wave Ocean's **local classical simulated annealing**. No QPU or quantum cloud backend is used; the experiments do not establish quantum advantage.

## Experimental setup

The supplied datasets contain CMT01–CMT14 from the Christofides benchmark collection. The extended learned-routing evaluation uses 14 source-derived benchmark cases with 8–120 customers, rather than claiming results on all 14 full-size original instances. Expanded training uses 84 source-derived graphs and 222 elite teacher solutions across six solver families. Each source-grouped holdout fold trains on 78 graphs from the other 13 source labels. The reported source-label audit found no leakage under that grouping. This is not a guarantee of geometric independence between source instances.

The final validation includes equal-cardinality comparisons, a four-way contribution ablation, and robustness runs with seeds 2026, 2037 and 2048. Exact and QUBO solvers are size-limited; skipped runs are recorded rather than treated as failed solutions.

## Results

The following values are from the saved [final summary](results/final_validation/final_summary.csv) and the notebook's recorded final integrity checks.

| Metric | Recorded result |
| --- | ---: |
| Original mean held-out ranking accuracy | 96.15% |
| Expanded mean held-out ranking accuracy | 95.98% |
| Original mean precision@8 | 78.57% |
| Expanded mean precision@8 | 73.21% |
| Expanded GNN mean gain over geometric baseline | 0.63% |
| Expanded GNN wins over geometric baseline | 5/14 |
| Mean GNN-only contribution (ablation) | 0.51% |
| Mean cross-cluster contribution on GNN (ablation) | 4.38% |
| Mean combined contribution (ablation) | 4.86% |
| Mean best-GNN gain at equal node counts | 0.032% |
| Mean final-cost coefficient of variation across cases | 0.67% |
| Mean quality gap of practical solver subset | 0.00% |

The results suggest that cross-cluster refinement accounts for more of the measured improvement than learned coarsening alone. Expanded supervision did not improve mean ranking accuracy or precision@8, and learned coarsening did not consistently outperform geometric coarsening. The near-zero equal-cardinality gain further limits claims of a general learned-coarsening advantage. These observations are specific to the evaluated cases, solvers and budgets, not evidence of global optimality.

The notebook records 14/14 completed held-out routing, equal-cardinality and ablation cases, 42/42 robustness runs, and zero capacity, coverage or cross-cluster monotonicity violations in the final expanded-routing checks.

### Contribution ablation

![Recorded contribution ablation](figures/final_validation/ablation_contributions.png)

### Representative route evolution

![CMT10 route evolution](figures/final_validation/CMT10_route_evolution.png)

See [all final validation figures](figures/final_validation/) and [exported results](results/final_validation/) for the detailed comparisons.

## Repository structure

```text
cvrp-graph-coarsening/
├── CVRP_Graph_Coarsening_Final_Polished.ipynb
├── datasets/                 # CMT01–CMT14 XML instances and source notes
├── results/                  # CSV exports and experiment checkpoints
│   ├── advanced_interpretable/
│   └── final_validation/
├── figures/                  # Generated experiment figures
│   └── final_validation/
├── references/               # Original supplied reference archives
├── requirements.txt
├── .gitignore
└── README.md
```

## Running the notebook

The recorded notebook environment uses Python 3.11.14 and PyTorch 2.4.1 (CPU). The dependency list is inferred from notebook imports; it is not a fully pinned environment lockfile.

From the repository root, create an environment and install the dependencies:

```bash
python3.11 -m venv .venv
source .venv/bin/activate
python -m pip install --upgrade pip
python -m pip install -r requirements.txt
python -m jupyterlab
```

On Windows PowerShell, activate the environment with `.venv\Scripts\Activate.ps1` instead.

Open `CVRP_Graph_Coarsening_Final_Polished.ipynb`, select the new Python environment, and execute cells in order from the repository root. The notebook resolves `datasets/`, `results/`, `figures/` and `cache/` relative to the current working directory. A full run includes repeated solver searches and GNN training, and can be computationally expensive. The optional direct original-graph MTZ baseline is disabled by default. Existing exports may be overwritten when rerunning; preserve a separate copy if needed.

Saved notebook outputs and CSVs allow inspection without rerunning the experiments. The bundled pickle is a training checkpoint; only load it if you trust its provenance. For a fresh experiment, remove or move the checkpoint files if appropriate to the notebook's resume logic. Exact reproducibility across environments is not asserted.

## References and attribution

- Christofides, N., Mingozzi, A., & Toth, P. (1979). The vehicle routing problem. In *Combinatorial Optimization*, Wiley, Chichester, pp. 315–338. See the [dataset source notes](datasets/readme.txt) for XML format and distance rounding guidance.
- *Solving Vehicle Routing Problem and its variants using quantum computing (Group 2 – QAOA)*, mentored by Paweł Gora. The supplied graph-coarsening reference implementation is retained under `references/` with its original Apache 2.0 license and attribution intact.

The notebook distinguishes the paper-style baseline from the exploratory extensions. A complete bibliographic citation for the coarsening paper should be added once its exact publication details are confirmed.

## Licensing

The original reference implementation carries its own Apache 2.0 license. No project-wide license was supplied for this notebook. Dataset redistribution permissions are not established by the supplied source notes. Confirm the rights to distribute the notebook, datasets and associated artifacts before making this repository public; the upstream code license does not automatically license all included material.
