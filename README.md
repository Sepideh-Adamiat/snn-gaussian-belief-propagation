# Gaussian Belief Propagation with Spiking Neurons

[![Paper](https://img.shields.io/badge/Paper-Neuromorph._Comput._Eng._2026-b31b1b)](https://doi.org/10.1088/2634-4386/ae6f46)
[![Brian2](https://img.shields.io/badge/simulator-Brian2-blue)](https://brian2.readthedocs.io/)
[![License: MIT](https://img.shields.io/badge/License-MIT-green.svg)](LICENSE)

**Can a network of spiking neurons do exact Bayesian inference?**
This repository is the code for our paper, which shows how *Gaussian belief propagation*
can run on networks of leaky integrate-and-fire (LIF) neurons. Messages on a factor graph
are encoded in spikes, transformed by small spiking networks, and decoded back into
Gaussian distributions.

<p align="center">
  <img src="docs/figures/bayesian_brain_gap.jpg" width="85%" alt="Linking Bayesian inference to spiking neural activity">
</p>

> S. Adamiat, W. M. Kouw, B. de Vries. *A spiking neural network implementation of Gaussian
> belief propagation.* Neuromorphic Computing and Engineering **6**, 024021 (2026).
> [doi:10.1088/2634-4386/ae6f46](https://doi.org/10.1088/2634-4386/ae6f46)

---

## How it works

**1. Gaussian messages become firing rates.** Each message 𝒩(m, σ²) is represented by a
population of neurons with Gaussian tuning. A weighted average of the firing rates decodes
the message.

<p align="center"><img src="docs/figures/population_coding.jpg" width="75%" alt="Population coding of a Gaussian message"></p>

**2. Small spiking networks act as factor nodes.**

| Node | Spiking implementation |
|---|---|
| **Equality** (=) | Two input populations feed one output layer. The weights are learned with supervised **STDP**. |
| **Addition** (+) | A **convolutional SNN**: one message drives the input layer, the other sets the kernel's firing thresholds. |
| **Scaling** (×a) | Firing rates are kept and the neurons' preferred locations are rescaled. |

<p align="center">
  <img src="docs/figures/equality_node_stdp.jpg" width="48%" alt="STDP training of the equality node">
  <img src="docs/figures/summation_node_csnn.png" width="48%" alt="Convolutional SNN for the summation node">
</p>

**3. Connecting the nodes gives full inference algorithms.** Spike-based message passing
closely matches standard sum-product message passing for **Kalman filtering** and
**Bayesian linear regression**:

<p align="center"><img src="docs/figures/linear_regression_results.jpg" width="95%" alt="Bayesian linear regression: standard vs spike-based message passing"></p>

---

## Quick start

```bash
git clone https://github.com/Sepideh-Adamiat/snn-gaussian-belief-propagation.git
cd snn-gaussian-belief-propagation
pip install -r requirements.txt
jupyter lab notebooks/
```

Each folder is self-contained: notebooks read and write their data files by relative
path. The trained weights and message logs used in the paper are included, so you can run
`03` and `10` right away.

## What's inside

```
notebooks/
├── 01_population_coding.ipynb            encoding & decoding         (Fig. 5)
├── equality_node/
│   ├── 02_equality_node_train.ipynb      STDP training               (Fig. 7)
│   ├── 03_equality_node_test.ipynb       evaluation                  (Fig. 9)
│   └── synaptic_weights.npz              trained weights
├── summation_node/
│   ├── 04_summation_node_forward.ipynb   convolutional SNN, forward  (Fig. 12)
│   └── 05_summation_node_backward.ipynb  convolutional SNN, backward (Fig. 13)
├── multiplication_node/
│   └── 06_multiplication_node.ipynb      scaling, fwd & bwd          (Figs. 14–15)
└── examples/
    ├── 07_kalman_filter.ipynb            Kalman filtering            (Table 3)
    ├── 08_bayesian_linear_regression.ipynb                           (Table 5)
    ├── 09_blr_figure.ipynb               regression comparison       (Fig. 17)
    ├── 10_error_analysis.ipynb           MAE / RMSE per node         (Tables 4 & 6)
    └── sp_log*.csv, snn_log*.csv         exact vs spike-based messages (_k = Kalman)
```

<details>
<summary><b>Implementation notes</b></summary>

- In the Kalman and regression examples (`07`, `08`), the summation and scaling messages
  are computed by spiking networks. The equality update uses the closed-form rule
  (`sp_equality`), so the "Equality" errors in Tables 4 and 6 come from the spike-based
  messages that feed into it. The trained LIF equality network is evaluated on its own
  in `03`.
- `02` saves `weights0` and `weights1` from the same synapse group, so the two arrays in
  `synaptic_weights.npz` are identical. The two pathways learn nearly the same weights
  (Fig. 7).
- `07` runs `run_demo(y)` with its default arguments (`v = 3.0`, `P0 = 1.0`, `R = 2.0`),
  which reproduce Table 3.
- Spike generation is stochastic, so re-runs give values close to the paper's, but not
  bit-identical. The Kalman and regression notebooks run many Brian2 simulations and can
  take a while.

</details>

## Citation

```bibtex
@article{adamiat2026spiking,
  title   = {A spiking neural network implementation of Gaussian belief propagation},
  author  = {Adamiat, Sepideh and Kouw, Wouter M. and de Vries, Bert},
  journal = {Neuromorphic Computing and Engineering},
  volume  = {6},
  pages   = {024021},
  year    = {2026},
  doi     = {10.1088/2634-4386/ae6f46}
}
```

---

Code: [MIT License](LICENSE). Figures are reproduced from the paper, which is published
under [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/).
This work was funded by the Eindhoven Artificial Intelligence Systems Institute (EAISI),
TU Eindhoven.
