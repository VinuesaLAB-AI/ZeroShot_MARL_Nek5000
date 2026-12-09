# Nek5000 multi-agent reinforcement learning for power saving

Train flow-control policies in turbulent channels and deploy them on wing
boundary layers. The framework couples Nek5000 to Python/Stable-Baselines3
and supports evaluating exported policies directly inside Nek.

Related paper: **[Physics-guided surrogate learning enables zero-shot control
of turbulent wings](https://arxiv.org/abs/2604.09434)** (Wang et al., 2026).

## Workflow

Wall locations act as agents sharing a policy. Nek supplies local velocity
observations, the policy predicts blowing/suction actions, and the solver
advances the flow. During training, the resulting rewards update the learner;
evaluation keeps the policy fixed.

```mermaid
flowchart LR
    F[Nek5000 flow] --> S[Local velocity observations]
    S --> P[Shared policy]
    P --> A[Wall blowing/suction]
    A --> F
    F --> R[Reward]
    R --> L[Training update]
    L --> P
```

YAML files separate `runner` settings (learning, policies, rewards),
`simulation` settings (case, mesh, CFD, restarts), `logging` paths, and
`embedded` inference/recording options. See the [source guide](src/README.md)
and [case guide](envs/cases/README.md) for implementation details.

## Setup

Run commands from the repository root. Compilation requires Bash, GNU Make,
a Fortran compiler, and MPI C/Fortran wrappers (`mpicc`, `mpif77`). Use the
same MPI installation for Nek and `mpi4py`. The launchers source
`~/.bashrc.openmpi_ucx` and `~/.bashrc.miniforge`; adapt these to your machine.

For a new installation, inspect the helper scripts' installation paths first:

```bash
./utils/install_mpi.sh > log.mpi 2>&1
./utils/install_miniforge.sh > log.miniforge 2>&1
./utils/install_auto_env.sh nek > log.python 2>&1
```

The installer creates a Python 3.8 environment with SB3 1.x, Gym 0.24,
PettingZoo 1.19, and SuperSuit 3.5. Dependency specifications are in
[requirements.txt](requirements.txt) and
[install_auto_env.sh](utils/install_auto_env.sh).

To register this checkout in an existing environment:

```bash
source ~/.bashrc.openmpi_ucx
source ~/.bashrc.miniforge
python -m pip install -e . --no-deps
python utils/patch_supersuit.py
```

The SuperSuit patch avoids copying the MPI-connected environment when
`num_envs == 1`. Use `python utils/patch_supersuit.py restore` to undo it.

Extract the solver distributions before the first compilation:

```bash
./utils/initialize_solver.sh
```

Supply meshes, restart fields, and any trained checkpoints at the paths in
your YAML. `simulation.shared_data_path` with `shared_data_link: true` can
stage shared mesh files as symlinks.

## Compile a case

Build the directory selected by `simulation.compile_path`. Use `drl` for
coupled Python/Nek runs (`nek5000`) or `raw` for embedded evaluation
(`nek5000_solo`):

```bash
./utils/compile_case.sh --path envs/cases/lc_n7 --solver drl
./utils/compile_case.sh --path envs/cases/lc_n7_Bewley --solver raw
```

The wrapper selects the case's solver version, performs a clean rebuild,
and preserves the other executable. Recompile after changing `SIZE`,
observation dimensions, or build flags. Keep the compiled mesh and MPI
capacity consistent with the YAML.

## Coupled training and evaluation

The coupled launcher uses `simulation.nproc` Nek ranks plus one Python rank:

```bash
./execs/channel-run.sh --config conf/omega1_BASE/lc-omega1-SS-nes-org.yml \
    --mode train --load-agent False
```

Use `--load-agent True` to resume from a configured checkpoint, or
`--mode evaluate` for deterministic evaluation. Wing runs use
`./execs/wing-run.sh --config <wing-config.yml>`.

`runner.policy` is the full checkpoint filename stem, such as `best_model`.
Channel checkpoints are resolved under `runs/<agent_run_name>/logs/`.
Use repository-root-relative paths inside YAML files; coupled runs do not
support an absolute `restart_folder`.

`runner.if_eval` enables optional `best_model` selection at `runner.eval_freq`.
This is supportive automation for policy testing and faster convergence
feedback; it does not guarantee faster convergence.

Use `--dry-run` to inspect launch commands and `--help` for options. See the
[launcher guide](execs/readme.md) for sweeps and configuration overrides.

## Nek-only evaluation (embedded policy)

The SOLO launcher exports the policy, prepares the run, and launches only
Nek with `simulation.nproc` MPI ranks. It requires the **raw** build:

```bash
./execs/nek-solo-run.sh --config conf/omega1_BASE/solo/nes.yml
```

Channel configs in `conf/omega*/solo/` use `*_Bewley` cases with Type-I energy
accounting. Their physical setup, mesh, learned-policy scaling, and DRL
update interval match the training configs; evaluation runs are longer.
Baseline and analytic opposition-control configs are in the same folders
and require no learned checkpoint.

Use `--resume` to continue from the newest complete local solver checkpoint,
or `--mv-data yes` to archive an existing evaluation before replacing it.

Embedded export supports ReLU-hidden TD3/DDPG actors and deterministic SAC
actors. PPO and policies using `default_ddpg_linear_policy.yml` should use
coupled evaluation; the exporter does not preserve Identity hidden activations.
See the [embedded-policy guide](temp/docs/embedded_policy.md) for formats,
scaling, recording, and additional options.

## Rewards

Set `runner.reward_fn` to `dudy` for drag reduction or `net_gain` for
`alpha*R_tau + beta*R_pw + gamma*R_v3`. The latter combines drag reduction
with negative pressure-work and kinetic-energy costs; unit weights subtract
both costs from the saving.

Channel training cases `lc_n7`, `lc_n11`, and `lc_extra_n11` use **Type II**:
spatially average each signed cost, take its magnitude, then average in time.
The `*_Bewley` evaluation cases use **Type I**: take local absolute values
before spatial averaging. The case source determines this convention.

Channels switch reward modes at runtime. Wings use the `NETGAIN` build flag,
which must match the Python reward mode in coupled runs. Rebuild wings after
changing this flag. Coupled channel evaluation defaults to `net_gain` with
unit weights; override with `--reward-fn` and `--alpha/--beta/--gamma`.
Training and SOLO use their configured reward values.

**The wing recorder's reward is only a demonstration of the complete
closed-loop pipeline; its results are not assessed in the paper.** Wing
energy savings require separate flow-statistics and power-budget analysis.

See the [runtime reward guide](temp/docs/readme_runtime_reward_switch.md)
and [net-gain derivation](temp/docs/readme_POL_netgain.md) for details.

## Submit to SLURM

Generate a training job; append `--submit` to submit it:

```bash
./execs/sjob-gen.sh --case channel \
    --config conf/omega1_BASE/lc-omega1-SS-nes-org.yml \
    --mode train -J channel-train -t 24:00:00
```

Jobs are written to `execs/sjobs/`. Use `./execs/sjob-solo` for embedded
runs. Both interfaces accept `--print` and forward payload options after
`--`; see the [launcher guide](execs/readme.md).

## Monitoring and post-processing

**The post-processing examples demonstrate the workflow; their outputs are
not the final results reported in the paper.** Adapt paths, sampling windows,
and physical parameters to your own simulations.

```bash
python utils/monitor_runs.py
python post_processing/scripts/export_reward_components.py \
    --case 20011=net-gain --format both
```

Replace `20011` with your run ID. Standalone tools live in
`post_processing/scripts/`, shared helpers in `post_processing/postlib/`,
and figures/tables in `post_processing/Figs/` and `post_processing/Tables/`.
See the [post-processing overview](post_processing/README.md) and
[time-series guide](post_processing/README_tsrs.md).

[NekStatsPy](post_processing/nekstat/README.md) provides channel and wing
flow-statistics processing. Its configurations are templates for users who
run their own simulations and then process the resulting statistics:

```bash
python -m pip install -e ./post_processing/nekstat
# Edit the configuration for your data before running:
nekstat run post_processing/nekstat/configs/demo/channel_lc_post.yml
```

## Files and run layout

```text
conf/                       run and policy configurations
envs/cases/                 active channel and wing sources
envs/exp_cases/             experimental variants
envs/solver/                Nek solver distributions
src/                        Python environments and training code
execs/                      launchers and SLURM job generation
utils/                      setup, compilation, monitoring, archiving
post_processing/            analysis scripts, notebooks, and NekStatsPy
runs/<run>/logs/            saved policy checkpoints
runs/<run>/train/history/   live training logs and TensorBoard data
runs/<run>/history/         preserved training histories
runs/<run>/eval/            evaluation output and exported policies
data/results/               archived data and derived results
```

Starting training preserves the previous history and rebuilds `train/`.
Use `./utils/mv-data` to archive evaluation output and
`./utils/collect-results` to gather derived results and policy provenance.

## Citation

To cite the code, use the Zenodo DOI:
[10.5281/zenodo.25022817](https://doi.org/10.5281/zenodo.25022817).

If you use this workflow in research, cite the
[paper](https://arxiv.org/abs/2604.09434):

```bibtex
@misc{wang2026physicsguided,
  title         = {Physics-guided surrogate learning enables zero-shot control of turbulent wings},
  author        = {Wang, Yuning and Su{\'a}rez, Pol and Bode, Mathis and Vinuesa, Ricardo},
  year          = {2026},
  eprint        = {2604.09434},
  archivePrefix = {arXiv},
  primaryClass  = {physics.flu-dyn},
  doi           = {10.48550/arXiv.2604.09434},
  url           = {https://arxiv.org/abs/2604.09434}
}
```
