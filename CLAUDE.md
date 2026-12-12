# CLAUDE.md

## What this is

jiffyCodec: the reference Python implementation of **"Lossless SIMD Compression of LiDAR Range and
Attribute Scan Sequences"** (Jeff Ford, Jordan Ford, ICRA 2023, arXiv 2209.08196). It compresses
sequences of 2D LiDAR scans (range, second-return range, signal, reflectivity, near-IR) losslessly
(after optional quantization to an integer `precision`) using temporal/spatial prediction,
zigzag/delta coding, sparsity masks and SIMD integer packing (FastPFor via `pyfastpfor`), with
`zstandard` for side data.

## Layout

- `src/jiffyCodec.py` — the whole codec (single module, ~1300 lines). Key classes:
  `ByteStream` (bytes/file I/O), `NumpyCodec` pipeline stages (`Quantize`, `SelectIorPscan`,
  `Flatten`, `Delta`, `Zigzag`, `Pack`, `MaskedScanDelta`), entropy back-ends `P4`
  (`simdfastpfor256`) and `Zstd`, `Scan` (per-scan-type codec, adaptive I/P scan choice),
  `Stream` / `StreamWriter` / `StreamReader` (multi-scan frames, groups, header).
- `examples/dataset_reader.py` — reader for the Ouster `.npz` dataset format.
- `examples/encode_to_file.py`, `examples/decode_from_file.py` — encode a dataset to `.jiffy`;
  decode and display it (matplotlib GUI).
- `tests/test.py` — round-trip test on the bundled data (prints `Success!`).
- `data/os0-128.npz` — 50 frames of Ouster OS0-128 (128x1024) data, 72 MB, bundled.
- `dist/` — prebuilt sdist/wheel of version 0.1.0 (same code is on PyPI as `jiffyCodec`).

## Build / run (without Docker)

Python 3.10 exactly (3.11+ rejects the dataclass-instance field defaults in `jiffyCodec.py`),
`numpy<2`, `zstandard`, `pyfastpfor` (x86_64; macOS/ARM need the author's fork), plus `path<17`
and `matplotlib` for tests/examples (`path.Path.abspath()` was removed in path 17).

    pip install "numpy<2" zstandard pyfastpfor "path<17" matplotlib && pip install .
    python3 tests/test.py
    python3 examples/encode_to_file.py data/os0-128.npz     # writes ./os0-128.jiffy

## Docker (replication)

    docker build --progress=plain -t osrr/jsford64__jiffy-compression:demo .
    docker run --rm --name osrr_jiffy -e NVIDIA_VISIBLE_DEVICES=void osrr/jsford64__jiffy-compression:demo

CPU only. `docker/run_demo.sh` runs: (1) `tests/test.py`; (2) `encode_to_file.py`;
(3) a headless decode of the `.jiffy` file checked against the source within precision/2;
(4) `docker/benchmark.py`: per-scan-type lossless compression ratio and fps vs zstd-3/zstd-19/zlib-9,
the full 7-type stream with adaptive I/P vs I-only, and centimetre-precision range (the abstract's
"6x at 500+ scans/s" claim). Ends with `[demo] RESULT: PASS|FAIL`.
`docker/benchmark.py <file.npz>` works on any dataset in the same format (mount it in).

<!-- osrr-prebuilt-image -->
- Prebuilt image (instead of building): the fork's GitHub Actions workflow (`.github/workflows/osrr-docker.yml`)
  builds this Dockerfile on every push to `osrr-replication` and publishes it as a public package (linux/amd64):
  `docker pull ghcr.io/opensourceroboticsrepos/jsford64__jiffy-compression:demo`
  `docker tag ghcr.io/opensourceroboticsrepos/jsford64__jiffy-compression:demo osrr/jsford64__jiffy-compression:demo`
  then use the same `docker run` command as above. The demo itself still runs locally (data/GPU as noted above).
