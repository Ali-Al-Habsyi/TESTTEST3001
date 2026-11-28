# Creation Construction Cycle 2 · Prime results

This repository gives mathematical and computational solutions for the specified parts of Ali Najib’s *Architectural Designs for Omni-Intelligence*. It includes a runnable 2D and 3D active-observation benchmark, a solution for finite cyclic CrossDL equations, and a held-out study of inference routes through the DL-StarSystem. The open mathematical problems and the broader Omni-Intelligence objective remain open. [Read the proposal and supporting documents](https://github.com/Ali-Al-Habsyi/CREATION-CONSTRUCTION-CYCLE-2-PRIME/tree/91bf3f655f70fdc24821dd93e531914dd456beb6)

## Findings

- A Fourier observer estimates six hidden field coefficients from noisy local measurements. A controller compares every legal move and lens setting, accounts for motion slip, and plans using the remaining episode horizon.
- On 48 paired held-out episodes per dimension, planning ahead improved mean return over the strongest stationary policy by **0.06901 in 2D** and **0.00349 in 3D**. The paired 95% bootstrap intervals were **[0.03940, 0.10266]** and **[−0.00051, 0.01030]**. The 3D result is inconclusive.
- The finite cyclic graph solver gives a closed-form linear solution and implicit gradients for contractive nonlinear networks. In the nine-node example, the largest absolute discrepancy against finite-difference gradients was **3.74 × 10⁻¹¹**.
- A validation-selected route through the StarSystem improved wide-lens prediction in three of four runs. Direct focused-lens prediction was selected in all four runs.

These experiments use the source simulator’s known frequencies and noise model. The controller estimates the hidden episode phases from observations. The results apply to this test environment. [Derivations, comparisons, and scope](SOLUTION.md)

## Reproduce the results

The checked-in runs used Python 3.12.14, NumPy 2.3.5, and PyTorch 2.15.0+cpu on Linux with one PyTorch thread. The package requires Python 3.10 or later. The commands below recreate that environment on a matching Linux system.

```sh
python3.12 -m venv .venv
source .venv/bin/activate
python -m pip install 'numpy==2.3.5'
python -m pip install 'torch==2.15.0+cpu' --index-url https://download.pytorch.org/whl/cpu
python -m pip install -e .
OPENBLAS_NUM_THREADS=1 python -m unittest discover -s tests -v
OPENBLAS_NUM_THREADS=1 prime-solution --output reproduced
```

Add `--smoke` to exercise the complete pipeline with short episodes. To reproduce the website comparison, pass `--website-html /path/to/index.html` with the pinned website checkout. The original `crossdl` command is also available. Its implementation and original tests are copied unchanged from the research repository. [Pinned research code](https://github.com/Ali-Al-Habsyi/CREATION-CONSTRUCTION-CYCLE-2-PRIME/tree/91bf3f655f70fdc24821dd93e531914dd456beb6) · [Pinned website source](https://github.com/Ali-Al-Habsyi/Ali-Al-Habsyi.github.io/tree/0d0f17c149e93ed54046209737f7a9dd72abc8a2)

| Output | Contents |
| --- | --- |
| [Solution report](SOLUTION.md) | Mathematical derivations, source coverage, evaluation, and open questions |
| [Benchmark summary](results/summary.json) | Configuration, mean metrics, and paired bootstrap intervals |
| [Per-episode results](results/active-episodes.csv) | Returns, reconstruction and forecast errors, and motion and lens usage |
| [Cyclic graph checks](results/equilibrium.json) | Residuals, gradient checks, and graph-walk truncation errors |
| [StarSystem route study](results/routing.json) | All validation route scores and direct and selected held-out errors |
| [Website audit](results/website-comparison.csv) | The site’s published returns alongside the independent reruns |
| [Original benchmark reruns](results/upstream) | Four complete reports, including the recorded trajectories |
