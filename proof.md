# PC-207: Multi-Shard Computational Audit & Parameter-Sweep Dataset (Partial Result)

**Problem:** `PC-207` — *Shell evolution and neutron halos near the neutron drip line*  
**Field:** `nuclear`  
**Submission type:** Machine-verified **partial computational result / archive audit** (does **not** claim to resolve `PC-207`).

---

## 1. Problem Scope and Honest Boundary

> The neutron drip line is the boundary at which adding neutrons to a nucleus of fixed proton number ceases to yield states bound against prompt neutron emission. In weakly bound neutron-rich isotopes approaching this limit, canonical spherical magic neutron numbers can erode, new subshell closures can emerge, and weakly bound valence neutrons can form spatially extended halos. Starting from microscopic nuclear interactions with continuum coupling, determine: (1) whether radial-density-driven shell quenching occurs near the neutron drip line and which canonical or emergent neutron closures (such as N = 28, 32, 34, 40, 50, and 82) persist or disappear in neutron-rich chains beyond the established N = 20 breakdown; and (2) whether diffuse two- or multi-neutron halos exist beyond the pf shell (above the heaviest confirmed halo 37Mg, including for A > 80), yielding quantitative predictions for separation energies (S_n, S_{2n}), first 2+ excitation energies, B(E2) transition strengths, and matter radii testable at rare-isotope facilities.

**What this submission establishes:**
1. Lossless, SHA-256-indexed archive of `4` completed simulation/sweep shard(s) (`16384` total records; solver source `data/solve.cpp.gz`; zero non-finite entries; `0` reported failures where tracked; `0/0` unique seeds where recorded).
2. Independent pure Python 3 standard-library recomputation (`verify.py` / `verify.sh`) of exact manifest checksums, byte lengths, schema integrity, record counts, and **all `19` numeric summary fields** (`min`, `max`, `mean`, `std`, `count`), plus `3/3` fail-closed tamper rejections.

> **Conditional-prior notice (Woods–Saxon ensemble):** This independent-particle spherical Woods–Saxon sweep samples an **uncalibrated uniform parameter prior** (`r0 in [1.20022, 1.29878] fm`, `a in [0.570726, 0.739555] fm`, `depth in [48.032, 53.5838] MeV`, `spinorbit in [16.0294, 27.8305] MeV fm^2`) rather than fitting experimental spectra or self-consistent EDFs. All gap statistics and rankings are strictly **conditional on this chosen prior**.

**What remains open (not claimed here):**
From microscopic interactions with continuum coupling, determine whether near-dripline shell quenching occurs, which closures (N = 28, 32, 34, 40, 50, 82) persist or erode beyond N = 20, and whether multi-neutron halos exist beyond the pf shell (above 37Mg, including A > 80), predicting S_n, S_2n, first 2+ energies, B(E2), and matter radii.

*(Important scope note: This archive provides reproducible numerical output and statistical diagnostics from our own standalone solver `data/solve.cpp.gz`. It does not replace full convergence studies, experimental measurements, self-consistent first-principles calculations, or analytical proofs required to close `PC-207`.)*

---

## 2. Archived Shards and Provenance

| Compressed Shard | Schema | Records |
|---|---|---:|
| `results_0.json.gz` | `rows` | 4096 |
| `results_1.json.gz` | `rows` | 4096 |
| `results_2.json.gz` | `rows` | 4096 |
| `results_3.json.gz` | `rows` | 4096 |

- Total records verified: **`16384`**
- Compressed `data/` footprint: **`865.6 KB`** (lossless `gzip -9 -n`, `mtime = 0`)
- Solver metadata sample: `{"task": 0}`

---

## 3. Exact Recomputed Summary Statistics

All entries below are recomputed directly from the compressed JSON shards by `verify.py` (relative tolerance `1e-9`; full field table in `summary.json`).

| Field | Count | Min | Max | Mean | Std |
|---|---:|---:|---:|---:|---:|
| `N` | 16384 | 12 | 108 | 59.8989 | 24.765 |
| `Z` | 16384 | 8 | 48 | 27.9951 | 12.1132 |
| `a` | 16384 | 0.570726 | 0.739555 | 0.663901 | 0.0501733 |
| `depth` | 16384 | 48.032 | 53.5838 | 50.8308 | 1.5881 |
| `n_2j` | 16384 | 1 | 11 | 4.71362 | 3.1243 |
| `n_Fermi` | 16384 | -9.15197 | 0.969857 | -0.701143 | 1.4102 |
| `n_gap` | 16384 | 0 | 8.04121 | 0.335162 | 0.818855 |
| `n_l` | 16384 | 0 | 5 | 2.16254 | 1.57278 |
| `n_resp` | 16384 | 8.56925 | 236.254 | 41.185 | 30.4949 |
| `n_sumE` | 16384 | -1497.62 | -119.412 | -677.791 | 331.667 |
| `p_2j` | 16384 | 1 | 9 | 5.18579 | 2.61664 |
| `p_Fermi` | 16384 | -43.0406 | -8.565 | -20.9679 | 4.71645 |
| `p_gap` | 16384 | 0 | 12.1426 | 1.42558 | 2.67 |
| `p_l` | 16384 | 0 | 4 | 2.42456 | 1.14155 |
| `p_resp` | 16384 | 6.03058 | 23.7322 | 14.8235 | 4.40038 |
| `p_sumE` | 16384 | -1607.35 | -159.092 | -818.105 | 324.944 |
| `q` | 16384 | 0 | 0 | 0 | 0 |
| `r0` | 16384 | 1.20022 | 1.29878 | 1.25517 | 0.0284298 |
| `spinorbit` | 16384 | 16.0294 | 27.8305 | 21.7545 | 3.60321 |

---

## 4. Independent Verification

Run `bash verify.sh` (pure Python 3 standard library, zero external dependencies). It verifies:
1. Exact `gz_sha256`, `gz_bytes`, `raw_sha256`, and `raw_bytes` for every artifact in `data/manifest.json`.
2. Zero `NaN`/`Inf` values, schema consistency, record counts, failure totals, and seed uniqueness across all `4` shards.
3. Exact recomputation of all `19` numeric fields in `summary.json`.
4. Fail-closed rejection of `3/3` tamper tests (`bad_manifest_sha`, `perturbed_count`, `perturbed_stat`).

---

## 5. Sources (from problem definition)

- *Untitled*, (1994) — https://arxiv.org:443/pdf/nucl-th/9411003 [posed]
- *DOE/NSF Nuclear Science Advisory Committee, "A New Era of Discovery: The 2023 Long Range Plan for Nuclear Science" (2023)*, NSAC 2023 Long Range Plan — https://nuclearsciencefuture.org/wp-content/uploads/2024/03/23-G06476-2024-LRP-8.5x11-pcg-v1.5-3.14.24.pdf [posed]
- *Untitled*, Reviews of Modern Physics, (2020) — https://arxiv.org:443/pdf/1805.06501 [restated as open]
- *Untitled*, Progress in Particle and Nuclear Physics, (2026) — https://arxiv.org:443/pdf/2607.21730 [restated as open]
- *DOE/NSF Nuclear Science Advisory Committee, "A New Era of Discovery: The 2023 Long Range Plan for Nuclear Science" (2023)*, NSAC 2023 Long Range Plan — https://nuclearsciencefuture.org/wp-content/uploads/2024/03/23-G06476-2024-LRP-8.5x11-pcg-v1.5-3.14.24.pdf [survey]
