# Post-processing demonstrations

> **Demonstration only.** The scripts, notebooks, and example configurations in
> this directory illustrate the post-processing workflow. The included example
> outputs and figures are **not the final results reported in the paper**.

Use these examples as starting points for analysing your own simulations.
Adapt the case selections, input paths, sampling windows, and physical parameters
to the data you generate.

- [`scripts/`](scripts/) contains the standalone analysis and plotting tools.
- [`postlib/`](postlib/) contains shared helpers used by the scripts and notebooks.
- [TSRS instructions](README_tsrs.md) describe point time-series processing.
- [NekStatsPy](nekstat/README.md) provides flow-statistics post-processing. Its
  configurations are templates for users who run their own simulations and
  then post-process the resulting statistics.
