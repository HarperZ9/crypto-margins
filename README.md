<p align="center">
  Part of the <a href="https://harperz9.github.io/">HarperZ9 five-flagship ecosystem</a> |
  Flagships: <a href="https://github.com/HarperZ9/buildlang">BuildLang</a> &amp; <a href="https://github.com/HarperZ9/flywheel">The Flywheel</a> |
  <a href="https://harperz9.github.io/research.html">Sovereign Epistemics Research</a>
</p>

# crypto-margins

Reproducible post-quantum lattice security metrology, full-parameter cost baselines, and concrete `BKZ-2.0` / `g6k` dual-sieve experiments for standardized NIST primitives (`FIPS 203 ML-KEM` and `FIPS 204 ML-DSA`), backed by commit-pinned JSON receipts in `results/`.

[![ecosystem: Sovereign Stack 2026-12-01](https://img.shields.io/badge/ecosystem-Sovereign_Stack_2026.12.01-e6e1d6?style=flat-square&labelColor=1a1712)](https://harperz9.github.io/)
[![standards: FIPS 203 & FIPS 204](https://img.shields.io/badge/standards-FIPS_203_%7C_FIPS_204-e6e1d6?style=flat-square&labelColor=1a1712)](project-docs/FINDINGS.md)
[![receipts: 13 JSON artifacts](https://img.shields.io/badge/receipts-13_JSON_artifacts-e6e1d6?style=flat-square&labelColor=1a1712)](results/)
[![license](https://img.shields.io/badge/license-see_LICENSE-e6e1d6?style=flat-square&labelColor=1a1712)](LICENSE)

## Tools Are Philosophy

Cryptographic assurance requires open metrology where anyone can re-run the estimator, inspect the lattice basis, check parameter assertions directly against the published standard, and audit negative cryptanalytic hypotheses alongside positive reproductions. `crypto-margins` encodes three operational invariants: parameters are asserted directly against primary NIST standard tables (`FIPS 203 Table 2` and `FIPS 204 Table 1`) rather than trusted from vendored presets, every numerical claim lands in `results/*.json` stamped with exact `SageMath`, `lattice-estimator`, `fpylll`, and `g6k` versions and wall-clock timings, and empirical null results stay permanently in the public ledger so closed attack avenues never have to be re-guessed.

Inside Zain Dana Harper's Sovereign Epistemics Stack ([harperz9.github.io](https://harperz9.github.io/)), `crypto-margins` provides the empirical post-quantum lattice baseline feeding [`BuildLang v2.1.0`](https://github.com/HarperZ9/buildlang) (`N86` defensive PQC/NTT/LLL kernels, `N94` cryptanalysis suite, and `N97` Ozaki-II precision linear algebra) and [`The Flywheel v2.2.0`](https://github.com/HarperZ9/flywheel) (`pqc_security_oracle`), alongside [`The Playground / Superframe v2.1.0`](https://github.com/HarperZ9/superframe), [`RAW DX12 v7.1.0`](https://github.com/HarperZ9/raw), and [`The Commons / CMMNS v3.12.0`](https://github.com/HarperZ9/cmmns).

## Reproducible Post-Quantum Lattice Findings ([`project-docs/FINDINGS.md`](project-docs/FINDINGS.md))

All five investigations (`F1` through `F5`) run exclusively on synthetic LWE/MSIS instances generated in-process and record verifiable JSON artifacts under `results/`:

| Finding | Target Primitive / Regime | Toolchain & Receipt | Verified Measurement |
|:-|:-|:-|:-|
| **F1** | `NIST FIPS 203` (`ML-KEM-512`, `ML-KEM-768`, `ML-KEM-1024`) full parameter sets | `SageMath 10.9` + `lattice-estimator 53da598` ([`results/mlkem_baseline.json`](results/mlkem_baseline.json)) | Asserts `FIPS 203 Table 2` parity; primal uSVP core-SVP **`2^118.6` / `2^182.2` / `2^255.2`** classical (`2^107.6` / `2^165.4` / `2^231.6` quantum, `beta = 406 / 624 / 874`); MATZOV dual-hybrid best attack **`2^139.7` / `2^196.4` / `2^262.3`** |
| **F2** | Concrete primal uSVP Kannan embedding (`q = 3329`, `CBD(eta)`) | `fpylll 0.6.4` progressive `BKZ-2.0`, `10` trials/point (`results/usvp_eta*_n*.json`) | `10/10` planted vectors recovered per point; single-tour median block size exceeds estimator `beta` (`53.0` vs `44` at `eta=2, n=130`; `55.5` vs `53` at `eta=3, n=130`; `59.5` vs `55` at `eta=2, n=140`) |
| **F3** | Dual-hybrid sieve score distribution (`q = 3329`, `CBD(2)`, `k = 4` guessed coords) | `g6k c71e084` dual-lattice sieve across 6 shapes, `400` secrets/db (`results/dual_m*_nr*_k*.json`) | Wrong-guess std matches `sqrt(N/2)` within `5%`; mean correct-guess ratio matches exact CBD characteristic sum (`0.98` to `1.10`); reproduces Ducas-Pulles (`Crypto 2023`, `ePrint 2023/1850`) wide right-skewed fixed-secret spread (`q10..q90` = `0.46..1.8` at `m=25, nr=45` and `-0.3..2.5` at `m=25, nr=50`) |
| **F4** | Lattice re-randomization on fixed secrets (`m = 25, nr = 45, k = 4` from `400`-sample LWE pool) | `g6k` multi-round subset re-sampling ([`results/rerand_m25_nr40_k4_s11_20261009T073028Z.json`](results/rerand_m25_nr40_k4_s11_20261009T073028Z.json), `results/logs/rerand_s*.log`) | **Empirical null on repetition cost gain**: secret 11 (`15` rounds) mean `1.196` (`SE 0.069`, std `0.268`) and secret 12 (`20` rounds) mean `0.964` (`SE 0.086`, std `0.386`) show persistent target-norm confounding; `~4x` half-signal sieve savings require `100+` attempts (`0.5%` to `1%` tail hit rate), yielding a net loss |
| **F5** | `NIST FIPS 204` (`ML-DSA-44`, `ML-DSA-65`, `ML-DSA-87`) LWE key recovery & MSIS forgery | `SageMath 10.9` + `lattice-estimator 53da598` ([`results/mldsa_baseline_20261009T231103Z.json`](results/mldsa_baseline_20261009T231103Z.json)) | Asserts `FIPS 204 Table 1` (`q = 8380417`, `N = 256`); primal uSVP **`2^123.8` (`424`) / `2^182.2` (`624`) / `2^252.0` (`863`)**, dual-hybrid **`2^122.6` / `2^184.9` / `2^245.1`**, MSIS weak/strong **`2^123.5/2^121.8`**, **`2^186.3/2^175.8`**, **`2^265.4/2^253.5`**, MATZOV key recovery **`2^148.0` / `2^203.8` / `2^267.0`** |

## Repository Layout

- `src/mlkem_baseline.py`: Full `FIPS 203` (`ML-KEM-512/768/1024`) parameter assertions and `lattice-estimator` attack sweep.
- `src/mldsa_baseline.py`: Full `FIPS 204` (`ML-DSA-44/65/87`) LWE key-recovery and bundled MSIS unforgeability baseline.
- `src/usvp_concrete.py`: Kannan-embedding primal uSVP progressive `BKZ-2.0` solver comparing empirical recovery block size against predicted `beta`.
- `src/dual_hybrid_check.py`: `g6k` dual-lattice sieve and FFT/cosine distinguisher evaluating 625 candidate guesses across 400 fresh secrets per lattice.
- `src/rerandomize_check.py` & `src/analyze_rerand.py`: Multi-round sample-subset re-randomization harness and quantile/variance analyzer for fixed-secret score persistence.
- `src/predict_small.py`: Small-dimension parameter scaling helper for selecting concrete `BKZ` and `g6k` crossover shapes.
- `results/`: `13` JSON receipt artifacts and `results/logs/` execution traces recording estimator commits, solver parameters, and per-trial timings.
- `scripts/`: Reproducible environment bootstrap (`setup_g6k.sh`, `build_g6k_git.sh`) and batch sweep runners (`run_usvp.sh`, `run_dual_sweep.sh`, `run_rerand.sh`).

## Getting Started

### User Quickstart (Verifying Committed Receipts and Re-Randomization Logs)

You can audit all `13` committed JSON receipts and re-compute the `F4` lattice re-randomization statistics immediately using standard Python 3 and NumPy:

```bash
git clone -b research/lattice-baseline https://github.com/HarperZ9/crypto-margins.git
cd crypto-margins

# Verify all 13 JSON cryptographic receipts parse cleanly and print baseline headers
python3 -c "import glob, json; files = sorted(glob.glob('results/*.json')); assert len(files) == 13; [json.load(open(f, encoding='utf-8')) for f in files]; print('Verified', len(files), 'JSON receipts')"

# Re-run the F4 fixed-secret vs across-secret variance analysis from committed g6k logs
python3 src/analyze_rerand.py results/logs/rerand_s11.log results/logs/rerand_s12.log
```

### Developer Verification Walkthrough (Reproducing Full Estimator & Sieve Sweeps)

Full recomputation uses two reproducible Linux / WSL environments (`sage` with `SageMath 10.9` + `vendor/lattice-estimator`, and `g6kenv` built via `scripts/setup_g6k.sh` with `fpylll 0.6.4` + `g6k`):

```bash
# 1. Clone malb/lattice-estimator into vendor/lattice-estimator
git clone https://github.com/malb/lattice-estimator.git vendor/lattice-estimator

# 2. Recompute FIPS 203 (ML-KEM) and FIPS 204 (ML-DSA) full-parameter receipts (sage env)
python3 src/mlkem_baseline.py
python3 src/mldsa_baseline.py

# 3. Build fpylll + g6k from source and execute concrete uSVP / dual-sieve sweeps
bash scripts/setup_g6k.sh
bash scripts/run_usvp.sh
bash scripts/run_dual_sweep.sh
bash scripts/run_rerand.sh
```

## Ecosystem Integration and BuildLang v2.1.0 Migration Bridge

`crypto-margins` anchors the empirical parameter and lattice-reduction test vectors for post-quantum assurance across [`BuildLang v2.1.0`](https://github.com/HarperZ9/buildlang) (self-hosted Stage-2 zero-C compiler, `GAPS=0`, outperforming `gcc -O3` and `rustc -O3`) and [`The Flywheel v2.2.0`](https://github.com/HarperZ9/flywheel):

- **`BuildLang v2.1.0` `N86` Defensive PQC, NTT, and Lattice Kernels:** Connects `FIPS 203` (`q = 3329`) and `FIPS 204` (`q = 8380417`) parameter assertions directly to BuildLang's native constant-time Number Theoretic Transform (`NTT`), Barrett/Montgomery modular reduction, and integer `LLL`/`BKZ` lattice basis reduction kernels.
- **`N94` Native Cryptanalysis Suite & `BuildSDK` (`N109`) / `buildc port`:** Provides the deterministic migration target for porting `src/usvp_concrete.py`, `src/dual_hybrid_check.py`, and `src/analyze_rerand.py` from Python/Cython harnesses into standalone zero-C `.bld` binaries with reproducible seeded PRNG streams and `engine-receipt/1` output envelopes.
- **`N97` Ozaki-II High-Precision Gram-Schmidt (`GSO`) Engine:** Pairs higher-block-size lattice reduction (`beta > 70`, where hardware IEEE-754 `FP64` Gram-Schmidt orthogonalization suffers precision collapse) with BuildLang's `N97` Ozaki-II multi-component matrix engine (`8.29x` faster and `120x` more accurate than RTX 4090 hardware `FP64`).
- **`The Flywheel v2.2.0` `pqc_security_oracle` & Sovereign Stack Sealing:** Feeds verified `F1..F5` bit-security margins directly into `pqc_security_oracle` inside [`The Flywheel v2.2.0`](https://github.com/HarperZ9/flywheel) (`31` consolidated packages, `115/115` Three-Plate Oracle recall, `Data Forge` `283.7k` rows/s Merkle-sealed provenance) and [`The Commons / CMMNS v3.12.0`](https://github.com/HarperZ9/cmmns) (`465,147` multimodal records + RFC 6962 `cib-verify`), alongside GPU compute in [`The Playground / Superframe v2.1.0`](https://github.com/HarperZ9/superframe) (`40/40` BLD + `600/600` 5-backend GPU shaders) and [`RAW DX12 v7.1.0`](https://github.com/HarperZ9/raw) (`583/583` runtime checks).

## Responsible Metrology Policy

- All experiments run strictly on standard public specifications (`NIST FIPS 203`, `NIST FIPS 204`) and synthetic in-memory LWE challenges; zero third-party systems or live keys are ever touched.
- Any finding that appears to beat a published asymptotic or concrete security bound is treated as an implementation defect until verified by an independent recomputation, and coordinated with scheme designers and NIST/CFRG before publication.
