# Does inhibitory plasticity buy efficiency? A small E/I network study with an energy proxy

A small, self-contained Brian2 project (CPU only, runs in Google Colab) that asks whether
learning inhibitory synapses makes a spiking network **do the same work for less energy**, and what
happens to the network when its "fuel" runs short.

**This is a simplified, independent model. It is not a reproduction of any published study.**
The plasticity rule is the inhibitory STDP rule of Vogels et al. (2011); everything else
(network, energy proxy, decoding task, fuel model) is a deliberately simple toy built for this project.

## Short version

| Question | Answer in this model |
|---|---|
| Does inhibitory plasticity (Model B) save energy? | Yes, about 16% less than the fixed network (Model A), **but only because B fires less**. Per spike, the cost is identical. |
| Is B more efficient once firing rates are matched? | **No.** Against a rate-matched fixed network (A_matched), energy is equal and B decodes the input **about 11 points worse**. |
| Does B protect the network when fuel runs short? | **No evidence of it.** B keeps its firing rate up (homeostasis), which costs more energy, without better decoding. |

My initial hypothesis was that B would decode *better*. It was not supported, and I report it as such.

## Model

* 100 conductance-based leaky integrate-and-fire neurons (80 excitatory, 20 inhibitory), random
  connectivity (E to all p = 0.1, I to all p = 0.3), constant bias current plus independent Poisson
  external drive (100 inputs at 10 Hz per neuron). Time step 0.1 ms.
* **Model A (fixed):** inhibitory weights constant.
* **Model B (plastic):** inhibitory STDP (Vogels et al., 2011), target rate 20 Hz, learning rate 0.05 nS.
* **Model A_matched (control):** same as A, but the bias current is lowered (160 to about 151.9 pA,
  found by bisection) so that the excitatory rate matches B (about 20.6 Hz).
* All models in a comparison receive **identical connectivity and identical input** (paired seeds 42 to 51).
* First 30 s of every run are discarded so plasticity can settle.

## Energy proxy (relative units, not ATP)

`energy = spikes + C_SYN * synaptic events`, where a synaptic event is one spike arriving at one
target neuron. I tried `C_SYN` = 0, 0.05, 0.2; conclusions did not change. Real ATP costs are not
modelled, so only **relative** comparisons are meaningful.

## "Work" = decoding two input patterns

Pattern 1 adds extra external rate to excitatory neurons 0 to 39, pattern 2 to neurons 40 to 79
(gain +3%, chosen by calibration so that Model A is neither at chance nor at ceiling).
60 trials per seed (0.5 s stimulus, 0.3 s gap, random order). Features: total excitatory spike count in
each half. Classifier: linear discriminant analysis, 5-fold stratified cross-validation, repeated 3 times.
Energy is counted only inside stimulus windows.

## Results

### 1. Energy (10 seeds, 60 s each)

| | E rate (Hz) | spikes/s | energy/s (C_SYN = 0.05) |
|---|---|---|---|
| A fixed | 24.7 | 2476 | 4192 |
| A_matched | 20.5 | 2052 | 3476 |
| B plastic | 20.7 | 2069 | 3504 |

B uses 16.4% less than A, in exact proportion to its lower rate (rate −16.4%, energy −16.4%).
B vs A_matched: about +0.8%, i.e. the same. B's rate is also more consistent across seeds
(SD 0.08 Hz vs 0.28 Hz), consistent with homeostatic rate control.

### 2. Decoding (10 seeds)

| | Accuracy (%) | Energy/s in windows |
|---|---|---|
| A fixed | 79.8 | 4205 |
| A_matched | 82.9 | 3494 |
| B plastic | 71.4 | 3511 |

Primary comparison (pre-specified: the 95% CI of the paired difference must exclude 0):
**B − A_matched = −11.4 points, 95% CI [−19.1, −3.8], Cohen's dz = −1.07.** The hypothesis that B
decodes better is not supported; the data point the other way. (B costs about 0.5% more energy than
A_matched, statistically detectable but practically negligible.)

### 3. Fuel-tank stress test (5 seeds, exploratory)

Each neuron has a "tank" `eps` that refills at a rate set by a blood-supply factor and is drained by
every spike; a low tank raises the spike threshold. Tank level at normal supply defines the reference
point, so at 100% supply the network behaves like the one above. This is a toy with conventional
parameters, not mitochondrial metabolism.

| Supply | Accuracy A_matched | Accuracy B | B − A_matched (95% CI) | E rate A_matched / B (Hz) |
|---|---|---|---|---|
| 100% | 79.4 | 70.6 | −8.9 [−18.7, 0.9] | 20.6 / 20.7 |
| 50% | 80.7 | 76.3 | −4.3 [−12.3, 3.6] | 16.4 / 19.8 |
| 25% | 89.0 | 77.3 | −11.7 [−20.5, −2.9] | 11.2 / 14.7 |
| 10% | 92.0 | 86.6 | −5.4 [−16.3, 5.4] | 5.5 / 7.3 |

* B is lower in all four rows, but only the 25% interval excludes 0 (4 comparisons, 5 seeds, no
  multiplicity correction): read this as "no sign that B is protected", not as a precise effect size.
* **Both models decode better when fuel is scarcer.** I did not expect this and did not test the cause.
  A plausible but untested explanation: a higher threshold puts neurons closer to threshold, so the
  fixed input difference produces a larger relative change in spike counts. It is a property of this
  toy, not a biological claim. The tank never produced failure in the tested range.
* B holds its firing rate higher under starvation (at 10% supply, 7.3 vs 5.5 Hz), i.e. about 33% more
  spikes and therefore more energy, with no accuracy gain. Descriptive only.

## Limitations

* Tiny network (100 neurons); results may not carry over to larger or differently structured networks.
* One learning rate, one target rate, one stimulus gain, one decoder (spike counts of two halves).
* Accuracy per seed comes from 60 trials, so it is noisy (about ±5 points); conclusions rely on the
  paired comparison across seeds, not on single values.
* Energy is a relative proxy; synaptic cost relative to spike cost is unknown.
* Plasticity keeps running during the stimulus windows, so "learned weights" and "ongoing adaptation"
  are not separated. A control with plasticity frozen after warm-up would address this (not done).
* Fuel model parameters are conventional, not measured. Fuel results use 5 seeds and are exploratory.
* Prior work already links balanced excitation/inhibition to coding and metabolic efficiency
  (e.g. Sengupta et al., 2013). I do not claim novelty for the general idea.

## Repository structure

```
ei_balance_energy_efficiency.ipynb   # the whole study, run top to bottom (cells 0-17)
requirements.txt                     # Python dependencies
outputs/                             # CSV tables written by the notebook
outputs/figures/                     # figures written by the notebook
```

## Reproduce

Open `ei_balance_energy_efficiency.ipynb` in Google Colab (or locally after `pip install -r requirements.txt`)
and run the cells in order. Cell numbers appear in each cell's header comment.

| Part | Cells | What it does |
|---|---|---|
| Setup and model | 0-4 | install, parameters, input generation, network model, helpers (required for everything) |
| Baseline A vs B | 5-11 | paired comparison, figures, convergence check, sensitivity grid, diagnostics |
| Energy | 12-13 | energy of A vs B; rate-matched control A_matched |
| Decoding | 14, 14b, 15 | two-pattern input and decoder; optional gain calibration; three-model comparison |
| Fuel tank | 16-17 | one-neuron demo (optional); fuel tank in the network |

Cell 13 needs cell 12; cell 15 needs cells 13-14; cell 17 needs cells 13-14. The long cells are 5, 8, 9, 12, 13, 15 and 17.
Cells 15 and 17 save their tables after every seed, so an interrupted run keeps its partial results.
Seeds are fixed (42 to 51); outputs go to `outputs/`.

## References

* Vogels, T. P., Sprekeler, H., Zenke, F., Clopath, C., Gerstner, W. (2011). Inhibitory plasticity
  balances excitation and inhibition in sensory pathways and memory networks. *Science*, 334, 1569-1573.
* Sengupta, B., Laughlin, S. B., Niven, J. E. (2013). Balanced excitatory and inhibitory synaptic
  currents promote efficient coding and metabolic efficiency. *PLoS Computational Biology*, 9(10), e1003263.
