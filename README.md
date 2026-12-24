# PC-207 Multi-Shard Computational Audit (Partial Result)

Machine-verified **partial computational result** archiving `4` completed shard(s) (`16384` records, `19` verified numeric fields) for Physics Commons problem **`PC-207`** (*Shell evolution and neutron halos near the neutron drip line*).

> **Conditional-prior notice (Woods–Saxon ensemble):** This independent-particle spherical Woods–Saxon sweep samples an **uncalibrated uniform parameter prior** (`r0 in [1.20022, 1.29878] fm`, `a in [0.570726, 0.739555] fm`, `depth in [48.032, 53.5838] MeV`, `spinorbit in [16.0294, 27.8305] MeV fm^2`) rather than fitting experimental spectra or self-consistent EDFs. All gap statistics and rankings are strictly **conditional on this chosen prior**.

- Does **not** claim to resolve `PC-207`; see [`proof.md`](proof.md) for exact scope boundaries, remaining open parts, full shard provenance, and summary tables.
- Reproducing:

```bash
bash verify.sh
```

## Files

- `proof.md` — scope, shard inventory, exact summary statistics, open boundary, and sources.
- `summary.json` — full recomputed numeric statistics across all shards.
- `verify.py` / `verify.sh` — pure Python 3 stdlib fail-closed verifier (`3/3` tamper tests).
- `check_output.txt` — deterministic verifier output (verified byte-identical across 2 runs).
- `data/` — lossless `gzip -9 -n` archive (`problem.json.gz`, `data/solve.cpp.gz`, result shards) + `data/manifest.json`.
- `log.md`, `manifest.json`, `trace/events.jsonl` — provenance log, SHA-256 index, and redacted trace.
