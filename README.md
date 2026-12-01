# UrjaDrishti ಊರ್ಜಾ ದೃಷ್ಟಿ

Day-ahead solar and wind forecasts for Karnataka, with a range for every hour.

[Design decisions](docs/BIBLE.md) · [Build log](docs/BUILD_LOG.md) · [Benchmark plan](docs/BENCHMARK_PLAN.md)

## Why

Solar and wind plants have to file tomorrow's hourly schedule by 10:00 today. If they deliver much more or less, they pay for the gap. One number per hour doesn't tell you whether tomorrow afternoon is a safe bet or a monsoon coin-toss.

So we forecast a range for every hour and flag the wide ones. At four Karnataka sites the model never trained on, our error was 6–9% lower than the best simple baseline, and the P10–P90 band covered 79–80% of hours (target 80%). On measured Belgian grid data, the grid operator's own forecast did better than ours, with about 16% lower error.

Every number here comes from a script and is saved in [`results/`](results/). We picked and committed the test sites and periods before changing the model ([`docs/V3_SEAL.md`](docs/V3_SEAL.md)), and scored each once.

## How it works

For each plant and each hour of tomorrow:

1. Take the ECMWF, GFS and ICON forecasts that were already published by 10:00. Nothing newer, and a test fails if something newer slips in.
2. Turn the weather into megawatts with pvlib (solar) and a turbine power curve (wind).
3. Predict P10 to P90 with LightGBM.
4. Calibrate the band separately for GREEN, AMBER and RED hours.
5. File the median, and send RED hours to a person.

```mermaid
flowchart TD
    A[ECMWF · GFS · ICON<br/>archived day-ahead runs] --> L[Filing-deadline filter<br/>only runs published by 10:00 D-1]
    L --> P[Physics<br/>pvlib · turbine power curve]
    P --> F[Features<br/>forecast-only, leak-tested]
    F --> Q[LightGBM<br/>9 quantiles]
    Q --> B[Blend toward a no-ML anchor<br/>weight chosen out-of-fold]
    B --> G{Physics gate<br/>0 ≤ q ≤ capacity · 0 at night}
    G --> T[Tier<br/>band width · model disagreement]
    T --> C[Conformal calibration<br/>per tier]
    C --> S[Schedule = P50<br/>RED → dispatcher]
    E[ERA5 / measured output<br/>truth only] -.target and scoring.-> Q
```

The physics does most of the work. The truth and the forecasts go through the same physics, so the model only has to learn how the weather forecast is usually wrong.

Using only what was available at 10:00 costs some accuracy. On our 2025–26 development year, solar error went from 4.96% to 5.36% and wind from 4.37% to 4.57%.

Calibrating one band for all hours looks right on average but covers too few of the risky hours. We call this the Flat-Band Trap. RED hours were 19–33% of hours but held 67–76% of the energy that missed the schedule by more than ±10%. Calibrating each tier separately raised their coverage by 9–12 points.

We also checked against NASA POWER satellite data, and still beat the average of the weather models by 3–10% at both solar sites. That comparison turned up a 30-minute timestamp bug, which we fixed before scoring any held-out data.

## The details

**Physics.** Solar is a 125 MWp / 100 MW AC plant:

$$P_{dc} = P_{dc,0}\,\frac{G_{poa}}{1000}\,\big(1 + \gamma\,(T_{cell} - 25)\big), \qquad P_{ac} = \min(0.96\,P_{dc},\ P_{ac,max})$$

Wind is a generic class-II turbine (cut-in 3 m/s, rated 12, cut-out 25):

$$P = 0.92\,P_{rated}\cdot \mathrm{clip}\!\left(\frac{v^3 - v_{in}^3}{v_{r}^3 - v_{in}^3},\,0,\,1\right) \quad \text{for } v_{in} \le v < v_{out}$$

Radiation is an average over the previous hour, so we take the sun's position at mid-hour.

**Which weather run.** Runs start every 6 hours and are usable about 6 hours later. For hour $t$ on day $D$, with deadline $d$ at 10:00 on $D-1$, we use the run from $N^*$ days earlier:

$$N^* = \min\{\,N : \lfloor t - 24N\,\text{h} \rfloor_{6\text{h}} + 6\,\text{h} \le d\,\}$$

In India that's the day-1 run for 00:30–04:30 and the day-2 run from 05:30 on. A test checks this on 200 random days.

**Model.** One LightGBM per technology and quantile, trained on the training year with fixed settings. Then we shift the whole distribution toward a no-ML anchor $a$ (the average of the three physics forecasts, or a ridge correction of them, called MOS):

$$\tilde q_\alpha = q_\alpha + w\,(a - q_{0.5})$$

We pick the anchor and $w$ by out-of-fold error, with folds blocked by month. Two earlier ways of choosing $w$ failed ([build log](docs/BUILD_LOG.md)).

**Tiers.** With band width $w = q_{0.9} - q_{0.1}$ and model spread $r$ (fractions of capacity): RED if $w \ge 0.25$ or $r \ge 0.40$, AMBER if $w \ge 0.10$, else GREEN. We set these by hand on development data. Then, per tier $k$, on held-out weeks:

$$E_i = \max(q_{0.1,i} - y_i,\ y_i - q_{0.9,i}), \qquad \hat Q_k = \text{the } \tfrac{\lceil (n_k+1)(1-\alpha) \rceil}{n_k}\text{ quantile of } \{E_i\}_{i \in k}$$

The band becomes $[\,q_{0.1} - \hat Q_k,\ q_{0.9} + \hat Q_k\,]$, clipped to capacity.

**Schedule.** P50 × capacity, clipped, and zero for solar at night. This part is a fixed rule with nothing learned.

**Small models.** For a device next to the plant, we compile the trees to native code, and train a small neural network to copy them:

$$\mathcal L = \tfrac{1}{9}\sum_\alpha \rho_\alpha\!\left(y - q^{s}_\alpha\right) + \lambda\,\tfrac{1}{9}\sum_\alpha \left|q^{s}_\alpha - q^{t}_\alpha\right|, \qquad \lambda = 1$$

$\rho_\alpha$ is the pinball loss, $q^s$ the small model and $q^t$ the big one.

## Results

Errors are nMAE, as a share of plant capacity. Solar counts daylight hours only. CRPS scores the whole range, lower is better. The tables are generated by `scripts/readme_numbers.py` and `scripts/bench_report.py`.

<!-- numbers:start (generated by scripts/readme_numbers.py; do not edit) -->
### Sealed tests, scored once

Four Karnataka sites that no model or design choice had seen, Apr 2025 – Oct 2026, forecasts as available at the real filing deadline:

| Site | Model nMAE | Best baseline (nMAE) | vs best | P10–P90 coverage | RED-hour coverage | Hours marked RED |
|---|---|---|---|---|---|---|
| Raichur solar | **5.61%** | average of 3 weather models (6.13%) | **−8.5%** | 79.0% | 82.6% | 23% |
| Kalaburagi solar | **5.96%** | average of 3 weather models (6.49%) | **−8.1%** | 79.5% | 79.2% | 23% |
| Bagalkot wind | **4.51%** | linear MOS (4.78%) | **−5.8%** | 80.3% | 80.7% | 19% |
| Davanagere wind | **4.92%** | linear MOS (5.26%) | **−6.5%** | 80.0% | 76.5% | 20% |

Measured output from the Belgian grid operator Elia, Nov 2025 – Oct 2026, against Elia's own day-ahead forecast issued at 11:00 the day before:

| Series | Model nMAE | Elia nMAE | Linear MOS nMAE | Quantile score model / Elia | P10–P90 coverage model / Elia |
|---|---|---|---|---|---|
| Limburg solar (measured) | 3.76% | **3.15%** | 3.85% | 0.0246 / 0.0209 | 85.1% / 79.5% |
| Belgian offshore wind (measured) | 8.94% | **7.47%** | 10.55% | 0.0566 / 0.0480 | 74.9% / 76.2% |

### Tiers and the Flat-Band Trap (development years)

| Period · technology | Hours GREEN / AMBER / RED | RED share of out-of-band energy | RED-hour coverage, one band for all hours | RED-hour coverage, per tier |
|---|---|---|---|---|
| Apr–Oct 2025 · solar | 31% / 40% / 29% | **67%** | 73.4% | **83.9%** |
| Apr–Oct 2025 · wind | 34% / 33% / 33% | **76%** | 65.4% | **74.7%** |
| Nov 2025 – Oct 2026 · solar | 44% / 33% / 23% | **69%** | 73.5% | **85.3%** |
| Nov 2025 – Oct 2026 · wind | 57% / 24% / 19% | **72%** | 69.6% | **78.9%** |

### Development checks

| Check | Solar | Wind |
|---|---|---|
| Error with a ~24 h lead → with the real 10:00 filing deadline (Nov 2025 – Oct 2026) | 4.96% → 5.36% | 4.37% → 4.57% |
| Pavagada: model vs average of 3 weather models, scored on ERA5 / on NASA POWER satellite data | 5.63% vs 6.67% / 6.46% vs 7.20% | – |
| Koppal: model vs average of 3 weather models, scored on ERA5 / on NASA POWER satellite data | 5.50% vs 6.26% / 6.88% vs 7.08% | – |
| How far ERA5 and NASA POWER disagree with each other (nMAE) | 7.3%–7.6% | – |
<!-- numbers:end -->

The baseline in each row is whichever no-ML option had the lowest error: the average of the three weather models, each one alone, or MOS.

Elia beats us on both Belgian series. We use three free global weather models at one grid point, and still beat MOS on both. Wind also fell short of 80% coverage in RED hours during the 2025 monsoon (75%).

### Speed on CPU

<!-- bench:start (generated by scripts/bench_report.py; do not edit) -->
Measured on an Apple M4 (CPU features: FEAT_DotProd, FEAT_I8MM, FEAT_BF16, FEAT_SME, FEAT_SME2), on one thread, over the validation period (Apr–Oct 2025). Raspberry Pi 5 results are in a separate table below. Latency is the median of at least 200 timed runs after warm-up, with p99 in brackets. Lower CRPS is better. The test list was written before measuring: [`docs/BENCHMARK_PLAN.md`](docs/BENCHMARK_PLAN.md).

**Solar: one plant-day forecast (24 hours, 9 quantiles)**

| Step | Size | Latency per plant-day | CRPS | Note |
|---|---|---|---|---|
| LightGBM 9 × 400 trees, Python API (starting point) | – | 11.14 ms (12.21 ms) | 0.0514 | 28,259 nodes |
| Smaller trees: 9 × 100 × 15 leaves (chosen on train-year out-of-fold CRPS) | – | 3.23 ms (3.68 ms) | 0.0515 | 4,933 nodes |
| …compiled to native code with treelite (C) | 734 KB | 247 µs (410 µs) | 0.0515 | identical outputs |
| …compiled with lleaves (LLVM) | – | 151 µs (308 µs) | 0.0515 | max Δ 1e-15 |
| mlp64_distilled (ONNX Runtime, fp32) | 30 KB | 22 µs (37 µs) | 0.0506 | max Δ 0.000 |
| mlp64_distilled (ONNX Runtime, fp16 weights) | 17 KB | 26 µs (29 µs) | 0.0507 | max Δ 0.001 |
| mlp64_distilled (ONNX Runtime, int8 dynamic) | 14 KB | 26 µs (33 µs) | 0.0506 | max Δ 0.011 |
| mlp64_distilled (ONNX Runtime, int8 static (QDQ, per-channel)) | 18 KB | 20 µs (21 µs) | 0.0513 | max Δ 0.082 |
| mlp64_distilled (ExecuTorch + XNNPACK, fp32) | 34 KB | 95 µs (171 µs) | 0.0506 | max Δ 0.000 |
| mlp64_distilled (ExecuTorch + XNNPACK, int8) | 17 KB | 99 µs (175 µs) | 0.0519 | max Δ 0.101 |

The compiled trees are 74× faster per plant-day than the starting point, with the same accuracy. The teacher (LightGBM 400×31) scores CRPS 0.0514.

| Student MLP | Params | MACs / row | CRPS plain | CRPS distilled |
|---|---|---|---|---|
| 16 hidden units | 1,001 | 960 | 0.0538 | 0.0519 |
| 32 hidden units | 2,505 | 2,432 | 0.0521 | 0.0512 |
| 64 hidden units | 7,049 | 6,912 | 0.0561 | 0.0506 |
| 128 hidden units | 22,281 | 22,016 | 0.0605 | 0.0515 |
| 256 hidden units | 77,321 | 76,800 | 0.0625 | 0.0509 |

Pruning a distilled 128-unit network to 64 units, then fine-tuning for 15 epochs, gives CRPS 0.0512 vs 0.0506 for a 64-unit network distilled from scratch.

Thread scaling (ONNX fp32, batches of 10 000): 1 thread 4.1 M rows/s, 2 threads 6.1 M rows/s, 4 threads 8.1 M rows/s

**Wind: one plant-day forecast (24 hours, 9 quantiles)**

| Step | Size | Latency per plant-day | CRPS | Note |
|---|---|---|---|---|
| LightGBM 9 × 400 trees, Python API (starting point) | – | 9.70 ms (10.67 ms) | 0.0484 | 21,761 nodes |
| Smaller trees: 9 × 100 × 15 leaves (chosen on train-year out-of-fold CRPS) | – | 2.84 ms (3.67 ms) | 0.0484 | 3,702 nodes |
| …compiled to native code with treelite (C) | 686 KB | 223 µs (299 µs) | 0.0484 | identical outputs |
| …compiled with lleaves (LLVM) | – | 127 µs (197 µs) | 0.0484 | max Δ 9e-16 |
| mlp32_plain (ONNX Runtime, fp32) | 12 KB | 19 µs (21 µs) | 0.0488 | max Δ 0.000 |
| mlp32_plain (ONNX Runtime, fp16 weights) | 8 KB | 25 µs (25 µs) | 0.0487 | max Δ 0.002 |
| mlp32_plain (ONNX Runtime, int8 dynamic) | 9 KB | 25 µs (30 µs) | 0.0499 | max Δ 0.020 |
| mlp32_plain (ONNX Runtime, int8 static (QDQ, per-channel)) | 13 KB | 18 µs (19 µs) | 0.0507 | max Δ 0.132 |
| mlp32_plain (ExecuTorch + XNNPACK, fp32) | 16 KB | 58 µs (109 µs) | 0.0488 | max Δ 0.000 |
| mlp32_plain (ExecuTorch + XNNPACK, int8) | 12 KB | 57 µs (110 µs) | 0.0505 | max Δ 0.055 |

The compiled trees are 77× faster per plant-day than the starting point, with the same accuracy. The teacher (LightGBM 400×31) scores CRPS 0.0484.

| Student MLP | Params | MACs / row | CRPS plain | CRPS distilled |
|---|---|---|---|---|
| 16 hidden units | 1,001 | 960 | 0.0488 | 0.0530 |
| 32 hidden units | 2,505 | 2,432 | 0.0488 | 0.0541 |
| 64 hidden units | 7,049 | 6,912 | 0.0535 | 0.0544 |
| 128 hidden units | 22,281 | 22,016 | 0.0542 | 0.0537 |
| 256 hidden units | 77,321 | 76,800 | 0.0541 | 0.0535 |

Pruning a distilled 128-unit network to 64 units, then fine-tuning for 15 epochs, gives CRPS 0.0531 vs 0.0544 for a 64-unit network distilled from scratch.

Thread scaling (ONNX fp32, batches of 10 000): 1 thread 5.0 M rows/s, 2 threads 7.5 M rows/s, 4 threads 10.3 M rows/s

**Where int8 starts to pay off on this CPU** (batches of 1 024, random weights, latency only)

| Hidden units | MACs / row | fp32 | int8 dynamic | int8 speed-up | ExecuTorch fp32 | ExecuTorch int8 |
|---|---|---|---|---|---|---|
| 64 | 6,848 | 261 µs | 416 µs | 0.63× | 489 µs | 498 µs |
| 256 | 76,544 | 615 µs | 942 µs | 0.65× | 613 µs | 596 µs |
| 1024 | 1,092,608 | 3.53 ms | 3.73 ms | 0.95× | 2.28 ms | 1.43 ms |
| 2048 | 4,282,368 | 16.67 ms | 9.30 ms | 1.79× | 9.47 ms | 3.90 ms |
<!-- bench:end -->

Compiling the trees gave most of the speed-up, about 75× over LightGBM's Python API with identical output. On solar a 30 KB network copying the trees scored CRPS 0.0506 against their 0.0514. On wind, distillation made every size worse, so we use a plain network. int8 only pays off at around 1,000 units per layer here, so we stay on fp32.

The benchmark also caught a bug: converting the wind network to fp16 broke it (CRPS 0.049 → 0.507). One constant input had a standard deviation of about 1e-6 and overflowed. We now set a floor on it.

### Raspberry Pi 5

One thread, latency per plant-day (median). treelite failed to install on the Pi.

| | LightGBM Python | Smaller trees, lleaves | Speed-up | Distilled or plain MLP, ONNX fp32 |
|---|---|---|---|---|
| solar | 17.52 ms | 391 µs | 45× | 53 µs (mlp64_distilled, CRPS 0.0511) |
| wind | 21.82 ms | 316 µs | 69× | 47 µs (mlp32_plain, CRPS 0.0486) |

Raw numbers: `results/bench_trees_pi5.json`, `results/bench_nets_pi5.json`.

## Run it

```bash
git clone https://github.com/ArushJain-697/UrjaDrishti.git && cd UrjaDrishti
bash scripts/reproduce.sh        # venv, fetch (~2 min, public APIs, no keys), train, evaluate, test
```

After the first fetch it runs offline.

```bash
python -m urja.eval.v3            # development report
python -m urja.bench.trees        # tree benchmarks
python -m urja.bench.nets         # neural-net benchmarks
python -m pytest -q               # 11 tests
```

LightGBM and PyTorch run in separate processes because they deadlock together on macOS.

The tests check that truth data never leaks into features, no weather run from after the deadline is used, the 30-minute bug stays fixed, output never goes impossible (like solar at night), more uncertainty never looks safer, and the data splits don't overlap.

## Folders

```
urja/data/          fetching and the filing-deadline rule
urja/physics/       solar and turbine models
urja/features/      features and time splits
urja/models/        LightGBM, calibration, small neural net
urja/uncertainty/   GREEN / AMBER / RED
urja/decision/      the schedule rule
urja/eval/          evaluation
urja/edge/, bench/  CPU benchmarks
scripts/            reproduce.sh, README tables, Pi benchmark
results/            JSON behind the numbers
docs/               design notes and logs
tests/              tests
```

## Limits

- Karnataka plant output is simulated, because real plant data isn't public. "Actual" is ERA5 weather run through our physics, so soiling, outages, curtailment and real turbine curves are missing. The Belgian check uses measured output, though Elia's solar values are scaled up from sampled sites.
- Plant sizes are modelled 100 MW blocks, not real nameplates.
- One weather grid point stands in for each whole Belgian series.
- The unseen sites share years with the training sites, so they test new places, not new times. A period from November 2026 is sealed for that.
- Deviation cost is approximated as energy outside ±10%. The real CERC rules differ and changed on 1 April 2026.
- We assume a 6-hour publication delay for weather runs. It really varies.
- CPU numbers are from one Apple M4 and one Raspberry Pi 5, one thread. We didn't measure energy.

## References

Glahn & Lowry (1972) for MOS. Romano, Patterson & Candès (2019) for conformalized quantile regression, and Vovk, Gammerman & Shafer (2005) for doing it per group. Hinton, Vinyals & Dean (2015) for distillation. Holmgren, Hansen & Mikofski (2018) for pvlib. Hersbach et al. (2020) for ERA5. CERC Deviation Settlement Mechanism Regulations, 2024.
