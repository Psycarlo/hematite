# Hematite vs Bitcoin Indexer Benchmark

> **Status:** Methodology, requirements, estimates, reproduction templates, and result placeholders ready.
> **Mainnet benchmark data:** Pending full-mainnet execution on dedicated hardware. All numbers in the *Estimates* sections are projections clearly marked as such—never fabricated results.

---

## 1. Executive Summary

This document defines a reproducible, full-mainnet benchmark methodology to evaluate **Hematite** against the leading Bitcoin indexing and Electrum server implementations:

| Implementation | Language | Storage Engine | Protocols Served | Reads `blk*.dat` Directly? |
| --- | --- | --- | --- | --- |
| **Hematite** | Blood | Custom immutable segmented tables + `mmap` (no external DB) | Electrum 1.4, Esplora REST | Yes (default; optional `--jsonrpc-import`) |
| **electrs (romanz)** | Rust | RocksDB | Electrum 1.4 | Yes (default) |
| **electrs (Blockstream)** | Rust | RocksDB | Electrum 1.4, Esplora REST | Yes (default; optional `--jsonrpc-import`) |
| **Fulcrum** | C++20 | RocksDB | Electrum 1.4 (+ Cash/BTC extensions) | No (JSON-RPC / ZMQ from `bitcoind`) |
| **rbitcoin** | Rust | Custom / embedded KV (verify exact commit) | Electrum / RPC (document scope at test time) | Verify at test time |
| **ElectrumX** *(optional baseline)* | Python 3 | LevelDB / RocksDB | Electrum 1.4 | No (JSON-RPC from `bitcoind`) |

### Why Mainnet Only?

Hematite's existing README benchmark ran on a synthetic 1,500-block regtest chain (672 MB) that fit entirely in RAM. While useful for micro-profiling, mainnet behaves qualitatively differently:

- **~900,000+ blocks** and **>1.1 billion transactions** (~700+ GB of raw `blk*.dat` files).
- **Cold-disk working set** far exceeds RAM on typical 16–64 GB machines; page-cache eviction, random IOPS, and segment/SST compaction dominate.
- **Heavy-tail script histories** (exchanges, SatoshiDice, inscriptions/Ordinals, consolidation txs) stress history pagination, UTXO lookups, and memory bounds.
- **Live mempool churn & reorgs** test lock contention, notification fan-out, and crash recovery.

### Core Objective

The goal is **not simply to rank implementations**. Whenever Hematite trails a competitor on any metric, this benchmark requires inspecting Hematite's implementation (`src/build.blood`, `src/merge.blood`, `src/segment.blood`, `src/store.blood`, `src/sync.blood`, `src/query.blood`, `src/electrum.blood`, `src/mempool.blood`) and documenting concrete, actionable engineering improvements with expected gains, trade-offs, and complexity.

---

## 2. Competitors & Justification

1. **Hematite** — System under test. Zero external database dependencies; immutable sorted segments with 256-row fence pointers (`HEMATIT2`), parallel segment merge (`MERGED_BYTES = 32 GiB`), direct `blk*.dat` reads (no duplicate block copy by default), single-binary Esplora + Electrum server.
2. **electrs (Blockstream fork)** — Direct architectural peer: serves both Esplora REST and Electrum, shares Hematite's CLI flags, and is the baseline used in `README.md`.
3. **electrs (romanz)** — Widely deployed lightweight Rust Electrum server optimized for single-user / personal nodes with low disk overhead (~70–100 GB index).
4. **Fulcrum** — Industry performance reference for high-concurrency public Electrum servers; written in C++ with aggressive RocksDB tuning and UTXO/scripthash caching.
5. **rbitcoin** — Rust-based competitor requested for direct comparison; pin exact repository URL, commit hash, and supported Electrum/query subset before running.
6. **ElectrumX** *(recommended additional baseline)* — Classic reference Electrum server. Including it anchors results against historical community benchmarks and highlights how modern compiled indexers compare to Python + LevelDB/RocksDB.
7. **Other optional candidates** *(include only if time/storage permits)*:
   - **Esplora / mempool.space backend** (Blockstream electrs variant with full asset/mempool features) — only if comparing Esplora REST workloads specifically.

---

## 3. Hardware & Software Requirements (with Sizing Guidance)

Because this benchmark will likely be executed on a new machine (and you may not have final hardware in hand yet), the configurations below let you plan disk, RAM, and wall-clock time with confidence.

### 3.1 Storage Budget (Full Bitcoin Mainnet, ~2026)

You only need **one** local, unpruned Bitcoin Core mainnet data directory shared sequentially across runs. **Do not** run two indexers simultaneously or allow any indexer to write inside Bitcoin Core's `blocks/` directory.

| Component | Estimated Disk Size (Steady State) | Peak During IBD / Compaction | Notes |
| --- | ---: | ---: | --- |
| **Bitcoin Core** (unpruned, `txindex=0`) | ~750–850 GB | ~850 GB | `blocks/` + `chainstate/` |
| **Hematite** (direct `blk*.dat` mode) | ~400–500 GB *(est.)* | ~550–670 GB *(~1.33× during segment merges)* | Default mode; **do not** use `--jsonrpc-import` unless testing copy mode (+800 GB) |
| **electrs (Blockstream)** (`--lightmode` off / full) | ~800–1,200 GB | ~1,400 GB | `--lightmode` is smaller (~450–650 GB) but omits full tx index; document mode clearly |
| **electrs (romanz)** | ~80–120 GB | ~150–200 GB | Compact index; relies on `bitcoind` for raw txs |
| **Fulcrum** | ~150–250 GB | ~300–400 GB | RocksDB UTXO + scripthash history; relies on `bitcoind` (`txindex=1` optional/recommended for some RPCs—verify!) |
| **rbitcoin** | *TBD (est. 150–500 GB)* | *TBD* | Measure on first run |
| **ElectrumX** | ~100–160 GB | ~200 GB | Compact history + UTXO DB |
| **OS + Toolchains + Logs + Benchmark Outputs** | ~60–100 GB | ~100 GB | Blood, Rust, C++, Python, `perf`/Instruments, CSV logs |

> [!IMPORTANT]
> **Can you fit everything on a 2 TB SSD?**
> **Yes, if you benchmark sequentially** (keep Bitcoin Core ~800 GB permanently, run one indexer at a time, record metrics & verify correctness, then archive or delete that indexer's DB before starting the next).
> **No, if you keep all 5–6 indexes on disk simultaneously** (that requires ~3.0–3.5 TB total, so use a 4 TB SSD or an external NVMe Thunderbolt/USB4 enclosure for archived DBs).

### 3.2 Recommended Hardware Tiers

| Tier | Example Machine | CPU / RAM | Storage | Suitability |
| --- | --- | --- | --- | --- |
| **Tier A — Apple Silicon Desktop (Recommended compact setup)** | **Apple Mac mini (M4 Pro / M5 / M6)**, 32–64 GB Unified Memory, **2 TB internal SSD** | 12–16+ cores, 32–64 GB RAM | 2 TB NVMe (~5–7+ GB/s seq, high IOPS) | **Great for sequential runs.** Keep `bitcoind` (~800 GB) + one indexer DB at a time (~100–1,200 GB peak). Watch free space (<150 GB free degrades APFS/NVMe write speed). For Blockstream electrs full mode, a **2 TB SSD is tight**—add an external 2–4 TB Thunderbolt NVMe or use 4 TB internal if keeping multiple DBs. |
| **Tier B — Apple Silicon Workstation** | **Mac Studio (M4 Max / Ultra or newer)**, 64–128 GB RAM, **4 TB SSD** | 14–32 cores, 64–128 GB RAM | 4 TB internal NVMe | Ideal macOS testbed; holds `bitcoind` + multiple indexers simultaneously with large OS page cache. |
| **Tier C — Dedicated Linux x86_64 Server (Gold standard for production parity)** | AMD Ryzen 9 7950X / 9950X or EPYC, 64–128 GB ECC/DDR5, **2× 4 TB PCIe Gen4/5 NVMe** | 16–32 cores, 64–128 GB RAM | 4–8 TB NVMe (separate NVMe or ZFS/ext4/XFS) | Best parity with real-world production deployments; full `perf`, `iostat`, `vmstat`, `blktrace`, and `drop_caches` support for true cold-disk measurements. |
| **Tier D — Budget / Minimum Viable** | Mini PC (Ryzen 7 / Intel Core Ultra), 32 GB RAM, 2 TB NVMe | 8 cores, 32 GB RAM | 2 TB NVMe | Viable sequentially; expect 2–3× longer IBD times and lower cache hit rates. Avoid <32 GB RAM (RocksDB + Hematite merges will thrash). |

#### macOS / Apple Silicon Specific Notes (Mac mini M4/M5/M6 2 TB)

1. **Free-space headroom on 2 TB:** With macOS (~40 GB) + Bitcoin Core (~800 GB), you have ~1.1 TB usable. Hematite (~450–670 GB peak) fits comfortably. Fulcrum (~250–400 GB) and romanz electrs (~150–200 GB) fit easily. Blockstream electrs full index (~1.2–1.4 TB peak) may hit disk limits on a 2 TB drive unless you either use `--lightmode` (and document it) or place the indexer DB on a fast Thunderbolt 4/5 NVMe SSD.
2. **Cold-cache testing on macOS:** Unlike Linux (`echo 3 > /proc/sys/vm/drop_caches`), macOS uses `sudo purge` to flush the unified buffer cache. Always record whether a query benchmark is **cold** (post-`purge` / post-reboot) or **warm** (repeated queries).
3. **File descriptor limits (`ulimit -n`):** Hematite maps segment and block files per thread (`raise_open_files()` in `src/limits.blood`), and concurrent Electrum load tests open thousands of sockets. Raise macOS limits before testing (`sudo launchctl limit maxfiles 65536 200000` and `ulimit -n 65536`).
4. **Thermal throttling:** Mac mini handles sustained loads well, but multi-hour full-mainnet IBD will push sustained CPU + SSD temperatures. Log ambient conditions and watch for throttling (`powermetrics` on macOS, `sensors` on Linux).
5. **APFS snapshots / Time Machine:** Disable local Time Machine snapshots (`tmutil disable`) during benchmarking so deleted indexer DBs actually free disk space immediately and don't distort disk I/O.

### 3.3 Estimated Performance Ranges (Projections — Not Measured Results)

> [!NOTE]
> The table below contains **rough engineering estimates** to help you budget wall-clock time on a modern 12–16 core, 32–64 GB RAM, PCIe Gen4/Apple NVMe machine (e.g., Mac mini M4 Pro / M5 / M6 or Ryzen 9) against a locally synced Bitcoin Core mainnet node. Replace with actual measurements in Section 7.

| Metric | Hematite *(est.)* | electrs Blockstream *(est.)* | electrs romanz *(est.)* | Fulcrum *(est.)* | ElectrumX *(est.)* |
| --- | --- | --- | --- | --- | --- |
| **Full Mainnet Sync (from local `bitcoind`)** | 3–10 hours *(untested past block 200k)* | 18–48 hours | 4–12 hours | 6–18 hours | 24–72+ hours |
| **Peak RAM during Sync** | 4–16 GB | 12–32 GB | 4–8 GB | 8–24 GB | 4–12 GB |
| **Steady-State RAM (idle + 1k clients)** | 0.2–2 GB | 2–8 GB | 0.5–2 GB | 2–8 GB | 1–4 GB |
| **Index Disk Size (Mainnet)** | ~400–500 GB | ~800–1,200 GB (full) / ~500 GB (light) | ~80–120 GB | ~150–250 GB | ~100–160 GB |
| **Warm Query Throughput (Electrum)** | Very High (100k+ req/s) | High (80k–180k req/s) | Moderate (5k–25k req/s) | Very High (100k+ req/s) | Low–Moderate (2k–10k req/s) |
| **Cold-Disk p99 Latency** | *TBD (depends on segment count & fence hit rate)* | Moderate (RocksDB bloom + SSTs) | Moderate–High | Low–Moderate | High |
| **New Block Notification Latency** | <50 ms (`waitfornewblock`) | 50–250 ms | 100–500 ms | 20–100 ms (ZMQ) | 100–500 ms |

---

## 4. Benchmark Methodology

### 4.1 Ground Rules

1. **Full Bitcoin Mainnet Only:** Every implementation indexes from **genesis (height 0)** to the same frozen/recorded tip height $H_{\text{target}}$, then remains connected to live mainnet for steady-state, mempool, new-block, and soak tests. No testnet, regtest, snapshots, or synthetic chains.
2. **Identical Environment:** Same machine, OS version, kernel, filesystem, NVMe drive, and local Bitcoin Core instance. Only **one** indexer runs at a time.
3. **Shared `bitcoind`, Zero Corruption Risk:**
   - Run Bitcoin Core once to full mainnet sync and verify it is healthy.
   - Indexers that read `blk*.dat` directly (Hematite, electrs romanz, electrs Blockstream) must only have **read** access to `blocks/`. Never run two indexers concurrently, and never mutate Bitcoin Core's data directory.
   - If any competitor requires `txindex=1` (e.g., Fulcrum for certain verbose tx queries, or ElectrumX), note it explicitly in the fairness matrix—ideally run `bitcoind` with the **same** `bitcoin.conf` across all runs (or document if `txindex=1` was enabled solely for a competitor, and note its ~70 GB extra cost).
4. **Distinguish Sync vs. Steady-State:** Never mix IBD/compaction measurements with steady-state query benchmarks. Wait until the indexer is fully caught up and any background compaction/merging has finished before starting query tests.
5. **Multiple Trials:**
   - **IBD:** Minimum 1 full mainnet run per implementation (2+ if fast enough, e.g., <6 hours) due to multi-hour runtime; log time-series telemetry every 5–10 seconds.
   - **Queries, concurrency, restart, new-block latency:** Minimum 3–5 trials; report **median, p50, p95, p99, and max**.
6. **Correctness Verification First:** Before recording throughput, verify that every implementation returns matching answers (txids, balances, UTXOs, merkle proofs, history lengths) on a canonical set of mainnet addresses and transactions. Document any intentional protocol differences (e.g., mempool ordering, genesis coinbase handling, duplicate BIP-30 coinbase `d5d27987...` / `e3bf3d07...`).
7. **Full Provenance:** Record exact Git commit hashes, compiler versions (`blood --version`, `clang --version`, `rustc --version`, `c++ --version`), build flags, OS/kernel version, hardware specs, and dates.
8. **No Fabricated Numbers:** Leave unmeasured cells as `TBD`. Never extrapolate regtest numbers into mainnet tables.

### 4.2 The 12 Required Measurements

| # | Category | Exact Metrics to Capture |
| --- | --- | --- |
| **1** | **Initial Blockchain Sync (IBD)** | Total wall-clock time (h:m:s), total CPU time (user + sys), average MB/s of raw block data processed, time to 25% / 50% / 75% / 100% height. |
| **2** | **Indexing Speed** | Blocks/sec and txs/sec across eras: Era 1 (0–250k), Era 2 (250k–500k), Era 3 (500k–750k), Era 4 (750k–tip, SegWit/Taproot/Ordinals). |
| **3** | **CPU & RAM Consumption** | Peak RSS during IBD, average/peak CPU % (core utilization), steady-state RSS (idle), RSS under 100 / 1,000 / 5,000 concurrent clients. |
| **4** | **Disk Usage & DB Growth** | Final index size on disk (`du -sb`), peak disk usage during IBD/compaction, write amplification (total bytes written to SSD / final DB size), growth per 1,000 new blocks. |
| **5** | **Disk I/O & DB Performance** | Read/write MB/s and IOPS during IBD and under cold/warm query load; compaction/merge pause durations (Hematite `merge_all` vs RocksDB compactions). |
| **6** | **Electrum Query Latency & Throughput** | Requests/sec and latency (p50, p95, p99) for: `blockchain.headers.subscribe`, `blockchain.block.header`, `blockchain.transaction.get`, `blockchain.transaction.get_merkle`, `blockchain.scripthash.get_balance`, `blockchain.scripthash.get_history`, `blockchain.scripthash.listunspent`, `blockchain.estimatefee`. Both **cold** and **warm** cache. |
| **7** | **Address History & Tx Lookup** | Stratified by address activity: (a) empty/unused, (b) normal wallet (1–50 txs), (c) active address (100–500 txs), (d) heavy/exchange address (1,000–10,000+ txs; note `--electrum-txs-limit` differences). |
| **8** | **Concurrent Client Load** | Throughput, p99 latency, error rate, and RAM at 10, 50, 200, 1,000, and 2,000+ concurrent Electrum TCP connections (each subscribed to headers + 20 scripthashes + mixed read workload). |
| **9** | **New Block Detection & Indexing Latency** | End-to-end time from `bitcoind` accepting a new mainnet block to: (a) indexer tip height updating, and (b) all subscribed Electrum clients receiving the header/scripthash notification. Measure across >=10 live mainnet blocks. |
| **10** | **Mempool Handling & Unconfirmed Queries** | Time to ingest full live mempool at startup, incremental mempool sync latency, query latency for unconfirmed tx/balance/history, memory overhead during high-mempool periods (>50k–200k txs). |
| **11** | **Restart & Recovery Performance** | (a) Clean shutdown (`SIGTERM`) + restart time to first served query; (b) Crash recovery (`SIGKILL` mid-IBD and mid-steady-state) + time to resume & data integrity verification. |
| **12** | **Prolonged Operation Stability** | 24–72 hour continuous mainnet soak test: RSS drift (memory leak check), file descriptor count drift, error/disconnect count, reorg handling (if observed), p99 latency stability over time. |

---

## 5. Deployment & Reproduction Guide

### 5.1 Step 1 — Shared Bitcoin Core Full Node Setup

Install Bitcoin Core (pin version, e.g., `v28.x` or `v29.x`) and sync full mainnet **once**.

Recommended `bitcoin.conf` (example path: `/data/bitcoin/bitcoin.conf`):

```ini
# Network & storage
server=1
prune=0
dbcache=8192

# RPC access (cookie auth used by default; user/pass optional)
rpcbind=127.0.0.1
rpcallowip=127.0.0.1
rpcport=8332
rpcworkqueue=128
rpcthreads=16

# ZMQ (used by Fulcrum / optional for others; ignored by Hematite)
zmqpubhashblock=tcp://127.0.0.1:28332
zmqpubhashtx=tcp://127.0.0.1:28333

# txindex:
# - Hematite, electrs (romanz), and electrs (Blockstream) do NOT need txindex=1.
# - Fulcrum works without txindex=1 for standard Electrum calls, though verbose tx
#   lookups can benefit from it. Keep txindex=0 unless a tested competitor requires it;
#   if enabled, record that fact for all runs so bitcoind state is identical.
txindex=0
```

Start and wait for full sync:

```bash
bitcoind -datadir=/data/bitcoin -daemon
bitcoin-cli -datadir=/data/bitcoin getblockchaininfo
# Confirm: "initialblockdownload": false, "pruned": false, blocks == headers
```

> [!CAUTION]
> **Protecting Shared Blockchain Data:**
> - Run all indexers under the same non-root user that owns `/data/bitcoin` (so `.cookie` and `blocks/blk*.dat` are readable), OR grant read-only group permissions to `blocks/`.
> - **Never** point any indexer's `--db-dir` / `datadir` inside `/data/bitcoin`.
> - **Never** run two indexers at the same time during benchmarking.

### 5.2 Step 2 — Directory Layout

Keep a clean, isolated layout so deleting an indexer's DB between sequential runs on a 2 TB drive is trivial and safe:

```text
/data/
├── bitcoin/                 # Shared, permanent (~800 GB) — NEVER delete
├── indexes/                 # Active indexer DB (one at a time on 2 TB SSD)
│   ├── hematite/
│   ├── electrs-blockstream/
│   ├── electrs-romanz/
│   ├── fulcrum/
│   ├── rbitcoin/
│   └── electrumx/
└── bench-results/           # Permanent CSVs, logs, hardware snapshots (<1 GB)
    └── YYYY-MM-DD_<host>/
```

### 5.3 Step 3 — Build & Run Configuration Per Implementation

Document the exact commit, compiler, and flags used. Default invocations against `/data/bitcoin`:

#### 1. Hematite

```bash
# Build (requires Blood 0.0.26 + Clang 16+; on Linux also lld)
cd /path/to/hematite
blood build
./hematite --version

# Run (reads /data/bitcoin/blocks directly; no duplicate block copy)
./hematite \
  --network mainnet \
  --daemon-dir /data/bitcoin \
  --db-dir /data/indexes/hematite \
  --electrum-rpc-addr 127.0.0.1:50001 \
  --http-addr 127.0.0.1:3000 \
  --monitoring-addr 127.0.0.1:4224 \
  --http-threads 4
```

*Notes:*
- Hematite creates `/data/indexes/hematite/mainnet` automatically.
- Prometheus metrics are exposed on `127.0.0.1:4224`.
- Default `--electrum-txs-limit` is `500` and `--utxos-limit` is `500`. Match these limits across competitors when benchmarking heavy addresses (or set higher, e.g., `10000`, consistently across all implementations).

#### 2. electrs (Blockstream fork)

```bash
# Build (release mode)
cargo build --release --locked

# Run (full index; for lightmode add --lightmode and document separately)
./target/release/electrs \
  --network mainnet \
  --daemon-dir /data/bitcoin \
  --db-dir /data/indexes/electrs-blockstream \
  --electrum-rpc-addr 127.0.0.1:50001 \
  --http-addr 127.0.0.1:3000 \
  --monitoring-addr 127.0.0.1:4224
```

#### 3. electrs (romanz)

```bash
# Build
cargo build --release --locked

# Run
./target/release/electrs \
  --network bitcoin \
  --daemon-dir /data/bitcoin \
  --db-dir /data/indexes/electrs-romanz \
  --electrum-rpc-addr 127.0.0.1:50001 \
  --monitoring-addr 127.0.0.1:4224
```

#### 4. Fulcrum

```ini
# /data/indexes/fulcrum/fulcrum.conf
datadir = /data/indexes/fulcrum/db
bitcoind = 127.0.0.1:8332
rpccookie = /data/bitcoin/.cookie
tcp = 127.0.0.1:50001
stats = 127.0.0.1:8080
# Set fast-sync (MB) proportionally to available RAM (e.g., 8192 on 32 GB, 16384 on 64 GB)
fast-sync = 8192
```

```bash
./Fulcrum /data/indexes/fulcrum/fulcrum.conf
```

#### 5. rbitcoin

```bash
# Pin repo URL, commit hash, build command, and exact CLI flags here before running:
# git clone <rbitcoin-repo-url>
# cargo build --release --locked
# ./target/release/rbitcoin <flags pointing to /data/bitcoin and /data/indexes/rbitcoin>
```

#### 6. ElectrumX *(optional baseline)*

```bash
# Environment variables
export COIN=Bitcoin
export NET=mainnet
export DB_DIRECTORY=/data/indexes/electrumx
export DAEMON_URL="http://$(cat /data/bitcoin/.cookie)@127.0.0.1:8332/"
export SERVICES="tcp://127.0.0.1:50001"
export CACHE_MB=4000
electrumx_server
```

### 5.4 Step 4 — Telemetry & Reproducible Harness Scripts

Store benchmark scripts under `bench/` (to be added alongside the first mainnet run) or run the reference shell loop below to capture uniform telemetry for every implementation.

#### Process & Disk Telemetry Sampler (`sample_telemetry.sh`)

```bash
#!/usr/bin/env bash
# Usage: ./sample_telemetry.sh <pid> <db_dir> <output.csv> [interval_sec]
set -euo pipefail
PID="$1"
DB_DIR="$2"
OUT="$3"
INTERVAL="${4:-10}"

echo "timestamp,elapsed_s,cpu_pct,rss_kb,db_bytes,open_fds" > "$OUT"
START=$(date +%s)

while kill -0 "$PID" 2>/dev/null; do
  NOW=$(date +%s)
  ELAPSED=$((NOW - START))
  # macOS & Linux compatible ps query
  PS_OUT=$(ps -o %cpu=,rss= -p "$PID" | awk '{print $1","$2}')
  DB_BYTES=$(du -sk "$DB_DIR" 2>/dev/null | awk '{print $1 * 1024}')
  OPEN_FDS=$(lsof -p "$PID" 2>/dev/null | wc -l | tr -d ' ')
  echo "$(date -u +%Y-%m-%dT%H:%M:%SZ),$ELAPSED,$PS_OUT,${DB_BYTES:-0},${OPEN_FDS:-0}" >> "$OUT"
  sleep "$INTERVAL"
done
```

#### Canonical Mainnet Query Dataset

Create a fixed JSONL dataset (`bench/workload_mainnet.jsonl`) sampled from confirmed mainnet blocks (frozen at height $\le H_{\text{target}}$) so every implementation answers the exact same queries:

- **1,000 random confirmed txids** spanning heights 0 to $H_{\text{target}}$ (including SegWit, Taproot, coinbase, and multi-input consolidation txs).
- **500 empty/unused scripthashes** (tests negative-lookup / bloom / fence-pointer speed).
- **500 normal wallet scripthashes** (1–50 history entries).
- **200 active scripthashes** (100–500 history entries).
- **50 heavy scripthashes** (1,000–10,000+ history entries).
- **500 block heights** for `blockchain.block.header` and `blockchain.transaction.get_merkle`.

#### Correctness Verification

Before running load tests, run a differential verifier that sends the same 1,000+ queries to Hematite and the reference implementation (e.g., Fulcrum or Blockstream electrs) at the same tip height and asserts:

- Exact match on `get_balance` (confirmed).
- Exact match on `listunspent` set (tx_hash, tx_pos, value, height).
- Exact match on `get_history` set (tx_hash, height) for confirmed transactions.
- Exact match on `get_merkle` (merkle branch, pos, block_height) and raw transaction hex.

---

## 6. Pre-Run Benchmark Checklist

Use this checklist before and during every benchmark run so no data is lost or invalidated.

### Environment & Prep
- [ ] Record machine model, CPU, core count, RAM, SSD model & interface, OS/kernel version, filesystem.
- [ ] Disable background noise: Time Machine local snapshots (`tmutil disable` on macOS), Spotlight indexing on `/data`, automatic updates, sleep/hibernation (`caffeinate -dims` on macOS).
- [ ] Raise file descriptor limits (`ulimit -n 65536` or higher).
- [ ] Verify Bitcoin Core is fully synced on mainnet (`initialblockdownload: false`, `pruned: false`), record `bitcoind --version` and `bitcoin.conf`.
- [ ] Verify free disk space on `/data` exceeds the peak requirement of the implementation under test + 150 GB headroom.
- [ ] Record exact Git commit hash, compiler version, and build flags for the implementation under test.

### Per-Implementation Execution
- [ ] Start with a completely empty DB directory (`/data/indexes/<impl>`).
- [ ] Start `sample_telemetry.sh` alongside the indexer process.
- [ ] Record exact start timestamp, milestone heights (250k, 500k, 750k, tip), and sync completion timestamp.
- [ ] Wait for all background compaction/merging to settle; record final DB size and total SSD bytes written (`smartctl` / `iostat`).
- [ ] Run differential correctness verification against reference output; log any discrepancies.
- [ ] Run **cold-cache** Electrum query suite (after `sudo purge` on macOS or `drop_caches=3` on Linux).
- [ ] Run **warm-cache** Electrum query suite (3–5 trials).
- [ ] Run concurrent client suite (10, 50, 200, 1,000, 2,000+ connections).
- [ ] Measure new-block detection & notification latency over >=10 live mainnet blocks.
- [ ] Measure mempool sync & unconfirmed query latency (record live mempool tx count and vsize).
- [ ] Measure clean restart (`SIGTERM`) and crash recovery (`SIGKILL` -> restart -> verify).
- [ ] Run 24–72 hour soak test (or document shortened duration if time-constrained).
- [ ] Archive all CSVs and logs to `/data/bench-results/<date>_<host>/<impl>/`.
- [ ] *(If on a 2 TB SSD)* Remove `/data/indexes/<impl>` before starting the next implementation.

---

## 7. Benchmark Results (Data Placeholders)

> Fill in these tables as each implementation completes on the target hardware. Do not mix results from different machines in the same table—duplicate Section 7 per hardware profile if testing multiple machines.

### 7.1 Test Environment & Software Provenance

| Field | Value |
| --- | --- |
| **Benchmark Date(s)** | `2026-12-29` to `2027-01-01` |
| **Machine / Model** | Apple M6 (arm64), 16 GB Unified Memory |
| **CPU** | Apple M6 (12 cores) |
| **RAM** | 16 GB Unified Memory (`17,179,869,184` bytes) |
| **Storage & Filesystem** | External Samsung PSSD T7 2.0 TB USB SSD, APFS (Spotlight disabled) |
| **OS & Kernel** | macOS 27.2 (Build 26B123), Darwin 27.2.0 (`RELEASE_ARM64_T8152`) |
| **Bitcoin Core Version & Config** | `v32.1.0` (`prune=0`, `txindex=0`, `dbcache=4096` for IBD -> `dbcache=1024` during indexer runs) |
| **Mainnet Tip Height ($H_{\text{target}}$)** | `982,614` (`1,508,483,972` confirmed transactions; Bitcoin Core IBD took `18h 37m 15s`, `905.11 GB`) |

| Implementation | Repo / Fork | Git Commit | Compiler / Runtime | Build Flags | Key Runtime Flags |
| --- | --- | --- | --- | --- | --- |
| **Hematite** | `Psycarlo/hematite` | `efa1567` (`v0.1.0`) | Blood `0.0.26` (`#26b18274`) + Apple clang `21.0.0` | `blood build` (`4 s`) | `--network mainnet --http-threads 4` (heavy-history test used `--electrum-txs-limit 10000 --utxos-limit 10000`) |
| **electrs (Blockstream)** | `Blockstream/electrs` | `TBD` | `rustc TBD` | `--release --locked` | `TBD` (full vs `--lightmode`) |
| **electrs (romanz)** | `romanz/electrs` | `TBD` | `rustc TBD` | `--release --locked` | `TBD` |
| **Fulcrum** | `cculianu/Fulcrum` | `TBD` | `clang++/g++ TBD` | `TBD` | `fast-sync=TBD` |
| **rbitcoin** | `TBD` | `TBD` | `rustc TBD` | `--release --locked` | `TBD` |
| **ElectrumX** | `spesmilo/electrumx` | `TBD` | Python `TBD` | `TBD` | `CACHE_MB=TBD` |

### 7.2 Initial Blockchain Sync (IBD), Resources & Storage (Metrics 1–5)

| Metric | Hematite | electrs (Blockstream) | electrs (romanz) | Fulcrum | rbitcoin | ElectrumX |
| --- | ---: | ---: | ---: | ---: | ---: | ---: |
| **Total IBD Wall Time** | `38h 53m 15s` (`139,995 s`) | `TBD` | `TBD` | `TBD` | `TBD` | `TBD` |
| **Total IBD CPU Time** | `7h 33m 32s` (`18.8%` avg) | `TBD` | `TBD` | `TBD` | `TBD` | `TBD` |
| **Avg Indexing Speed (blocks/s)** | `7.02` | `TBD` | `TBD` | `TBD` | `TBD` | `TBD` |
| **Era 1 (0–250k) blocks/s** | `33.60` *(0–503k combined)* | `TBD` | `TBD` | `TBD` | `TBD` | `TBD` |
| **Era 2 (250k–500k) blocks/s** | `33.60` *(0–503k combined)* | `TBD` | `TBD` | `TBD` | `TBD` | `TBD` |
| **Era 3 (500k–750k) blocks/s** | `4.54` (`503k–751k`) | `TBD` | `TBD` | `TBD` | `TBD` | `TBD` |
| **Era 4 (750k–tip) blocks/s** | `3.29` (`751k–982.6k`) | `TBD` | `TBD` | `TBD` | `TBD` | `TBD` |
| **Peak RAM during IBD (GB)** | `11.17` | `TBD` | `TBD` | `TBD` | `TBD` | `TBD` |
| **Steady-State Idle RAM (GB)** | `8.60` *(post-IBD)* / `10.17` *(post-restart)* | `TBD` | `TBD` | `TBD` | `TBD` | `TBD` |
| **Final Index Disk Size (GB)** | `342.79` (`343.09` at tip) | `TBD` | `TBD` | `TBD` | `TBD` | `TBD` |
| **Peak Disk Usage during IBD (GB)** | `369.03` (`+7.6%`) | `TBD` | `TBD` | `TBD` | `TBD` | `TBD` |
| **Total SSD Bytes Written (TB)** | `TBD` | `TBD` | `TBD` | `TBD` | `TBD` | `TBD` |
| **Write Amplification (Written / Final)** | `TBD` | `TBD` | `TBD` | `TBD` | `TBD` | `TBD` |
| **Max Compaction / Merge Pause (s)** | `TBD` *(max drop `33.31 GB`)* | `TBD` | `TBD` | `TBD` | `TBD` | `TBD` |

### 7.3 Electrum Query Latency & Throughput — Cold vs. Warm (Metrics 6–7)

#### Warm Cache (Throughput req/s | p50 / p99 ms)

*3 trials x 16 concurrent TCP connections x 3s each against 100 pre-warmed canonical mainnet items per category (`H_target = 982,614`), 0 errors.*

| Query | Hematite | electrs (Blockstream) | electrs (romanz) | Fulcrum | rbitcoin | ElectrumX |
| --- | ---: | ---: | ---: | ---: | ---: | ---: |
| `transaction.get` (random) | `42,965` \| `0.31 / 1.15` | `TBD` | `TBD` | `TBD` | `TBD` | `TBD` |
| `transaction.get_merkle` | `28,589` \| `0.48 / 1.64` | `TBD` | `TBD` | `TBD` | `TBD` | `TBD` |
| `scripthash.get_balance` (unused) | `45,762` \| `0.29 / 1.09` | `TBD` | `TBD` | `TBD` | `TBD` | `TBD` |
| `scripthash.get_balance` (1–50 txs) | `45,689` \| `0.29 / 1.08` | `TBD` | `TBD` | `TBD` | `TBD` | `TBD` |
| `scripthash.get_balance` (100–500 txs) | `45,474` \| `0.30 / 1.09` | `TBD` | `TBD` | `TBD` | `TBD` | `TBD` |
| `scripthash.get_balance` (1k–10k+ txs) | `45,079` \| `0.30 / 1.08` | `TBD` | `TBD` | `TBD` | `TBD` | `TBD` |
| `scripthash.get_history` (1–50 txs) | `43,852` \| `0.30 / 1.14` | `TBD` | `TBD` | `TBD` | `TBD` | `TBD` |
| `scripthash.get_history` (100–500 txs) | `14,560` \| `0.86 / 3.58` | `TBD` | `TBD` | `TBD` | `TBD` | `TBD` |
| `scripthash.get_history` (1k–10k+ txs) | `1,700` \| `6.88 / 29.45` *(limit `10k`, 535–9.7k txs)* | `TBD` | `TBD` | `TBD` | `TBD` | `TBD` |
| `scripthash.listunspent` (100–500 txs) | `34,411` \| `0.39 / 1.43` | `TBD` | `TBD` | `TBD` | `TBD` | `TBD` |
| `block.header` | `48,153` \| `0.28 / 1.02` | `TBD` | `TBD` | `TBD` | `TBD` | `TBD` |

#### Cold Cache (p50 / p95 / p99 ms)

*Sequential single-pass on untouched mainnet items immediately after `sudo purge` on macOS, 0 errors.*

| Query | Hematite | electrs (Blockstream) | electrs (romanz) | Fulcrum | rbitcoin | ElectrumX |
| --- | ---: | ---: | ---: | ---: | ---: | ---: |
| `transaction.get` (random) | `6.54 / 11.53 / 13.06` | `TBD` | `TBD` | `TBD` | `TBD` | `TBD` |
| `scripthash.get_balance` (1–50 txs) | `12.12 / 24.14 / 25.54` | `TBD` | `TBD` | `TBD` | `TBD` | `TBD` |
| `scripthash.get_history` (100–500 txs) | `79.31 / 178.73 / 211.60` | `TBD` | `TBD` | `TBD` | `TBD` | `TBD` |
| `scripthash.listunspent` (100–500 txs) | `4.12 / 30.91 / 57.21` | `TBD` | `TBD` | `TBD` | `TBD` | `TBD` |

### 7.4 Concurrency, Live Chain, Mempool, Recovery & Stability (Metrics 8–12)

| Metric | Hematite | electrs (Blockstream) | electrs (romanz) | Fulcrum | rbitcoin | ElectrumX |
| --- | ---: | ---: | ---: | ---: | ---: | ---: |
| **100 clients: throughput / p99 / RAM** | `63,426 req/s` / `2.38 ms` / `12.0 GB` *(0 errs)* | `TBD` | `TBD` | `TBD` | `TBD` | `TBD` |
| **1,000 clients: throughput / p99 / RAM** | `55,298 req/s` / `24.86 ms` / `11.9 GB` *(0 errs)* | `TBD` | `TBD` | `TBD` | `TBD` | `TBD` |
| **2,000 clients: throughput / p99 / RAM** | `50,847 req/s` / `53.69 ms` / `11.9 GB` *(0 errs)* | `TBD` | `TBD` | `TBD` | `TBD` | `TBD` |
| **New block -> tip updated (median / p99 ms)** | `288.8 / 615.6` *(56 live blocks)* | `TBD` | `TBD` | `TBD` | `TBD` | `TBD` |
| **New block -> all 1k clients notified (ms)** | `428.9` median / `751.6` p99 *(56 live blocks)* | `TBD` | `TBD` | `TBD` | `TBD` | `TBD` |
| **Initial mempool ingest time (s) @ N txs** | Included in `265.4 s` startup @ `104,117` txs | `TBD` | `TBD` | `TBD` | `TBD` | `TBD` |
| **Unconfirmed tx/history lookup p99 (ms)** | `0.123` *(p50 `0.083`, `99,554` mempool txs)* | `TBD` | `TBD` | `TBD` | `TBD` | `TBD` |
| **Clean restart time to ready (s)** | `265.39` *(`SIGTERM` stop `0.11 s`)* | `TBD` | `TBD` | `TBD` | `TBD` | `TBD` |
| **Crash (`SIGKILL`) recovery time (s) & valid?** | `~320 s`, valid *(tip `982,618`)* | `TBD` | `TBD` | `TBD` | `TBD` | `TBD` |
| **Soak test duration (h) & RSS drift (%)** | `9.23 h` *(ongoing)*, `-34.5%` (`12.37 -> 8.10 GB`) | `TBD` | `TBD` | `TBD` | `TBD` | `TBD` |
| **Soak test errors / disconnects** | `0` *(1,000 subscribed clients, FDs `1088 -> 1086`)* | `TBD` | `TBD` | `TBD` | `TBD` | `TBD` |

### 7.5 Correctness Verification Summary

| Comparison Pair | Queries Compared | Mismatches | Known / Explained Differences |
| --- | ---: | ---: | --- |
| Hematite vs. Fulcrum | `TBD` | `TBD` | `TBD` |
| Hematite vs. electrs (Blockstream) | `TBD` | `TBD` | `TBD` |
| Hematite vs. electrs (romanz) | `TBD` | `TBD` | `TBD` |

---

## 7A. Results: Apple Mac mini (M4 Pro, 48 GB), external NVMe, macOS 26.2 — Hematite and Fulcrum

> One machine, two servers: Hematite and Fulcrum. Every number is from the telemetry and test output in this
> run's folder; the scripts that produced them are listed at the end. **This was not a lab**: see 7A.6.

### 7A.1 Test Environment & Software Provenance

| Field | Value |
| --- | --- |
| **Benchmark Date(s)** | `2026-12-28` to `2026-12-30` (Fulcrum sync 12-28/29; Hematite sync and all query tests 12-30) |
| **Machine / Model** | Apple Mac mini `Mac16,11` |
| **CPU** | Apple M4 Pro, 14 cores (10 performance + 4 efficiency) |
| **RAM** | 48 GB |
| **Storage & Filesystem** | 8 TB NVMe in an external PCIe enclosure, APFS, not encrypted, 4.7 TB free at the start. Bitcoin Core's data, both indexes and a PostgreSQL tablespace share it |
| **OS & Kernel** | macOS 26.2 (25C56), Darwin 25.2.0 arm64 |
| **Bitcoin Core Version & Config** | `32.1` release binary, `txindex=1`, default `dbcache`, `rpcthreads=16`, `rpcworkqueue=128`, `rpcmaxconnections=128`, not pruned, no inbound peers |
| **Mainnet Tip Height ($H_{\text{target}}$)** | Hematite: `982,240` when it started, serving at `982,282`. Fulcrum: `982,230` |

| Implementation | Repo / Fork | Git Commit | Compiler / Runtime | Build Flags | Key Runtime Flags |
| --- | --- | --- | --- | --- | --- |
| **Hematite** | `Psycarlo/hematite` | `5b65871e` (binary sha256 `f5e736ab…bb184`) | Blood `0.0.26` (#26b18274) + Apple clang `17.0.0` | `blood build` | `--http-threads 4 --utxos-limit 100000 --electrum-txs-limit 100000`; block files read through a read-only grant, as its own account, inside a macOS sandbox |
| **Fulcrum** | `cculianu/Fulcrum` | `v2.1.4` (`02e22da`) + a local one-request-per-connection patch (see 7A.6) | Apple clang `17.0.0`, Qt `6.10.3` | release | `db_mem=8192` for the sync, `2048` after; `bitcoind_clients=4`; no ZMQ (polls every 2 s); `max_history=25000000` |

### 7A.2 Initial Blockchain Sync (IBD), Resources & Storage (Metrics 1–5)

| Metric | Hematite | Fulcrum |
| --- | ---: | ---: |
| **Total IBD Wall Time** | `6:25:03` (23,104 s), one run | `29:26:35` (105,995 s), one run |
| **Total IBD CPU Time** | `23,682 s` (user 7,227 + system 16,455) = 1.03 cores | `106,903 s` = 1.01 cores |
| **Avg Indexing Speed (blocks/s)** | `42.5` (65,212 txs/s) | `9.3` (14,212 txs/s) |
| **Era 1 (0–250k) blocks/s** | `5,709.1` (490,782 txs/s) | `499.0` (42,894 txs/s) |
| **Era 2 (250k–500k) blocks/s** | `102.0` (106,911 txs/s) | `22.3` (23,406 txs/s) |
| **Era 3 (500k–750k) blocks/s** | `26.2` (49,629 txs/s) | `6.6` (12,490 txs/s) |
| **Era 4 (750k–tip) blocks/s** | `21.0` (67,745 txs/s) | `4.1` (13,301 txs/s) |
| **Time to 25 / 50 / 75 % of height** | `0:00:41` / `0:37:47` / `3:08:44` | `0:08` / `3:02` / `13:15` (h:mm) |
| **Peak RAM during IBD (GB)** | resident `20.6`, of which its own memory (footprint) `1.11`; the rest is mapped index pages | resident `12.4`, footprint `17.0` |
| **Steady-State Idle RAM (GB)** | resident median `1.49` (0.07 to 13.5: mapped pages come and go); footprint median `0.12` | resident `0.06` to `2.8` (`db_mem=2048`) |
| **Final Index Disk Size (GB)** | `342.4` | `212.3` (`du -sk` as root, 2026-12-30, at the tip; `db_mem=2048`) |
| **Peak Disk Usage during IBD (GB)** | `367.6` | `TBD` |
| **Total SSD Bytes Written (TB)** | about `3.53 to 3.58` (device counter less the neighbours' rate) | `TBD` (not recorded) |
| **Write Amplification (Written / Final)** | about `10.3x to 10.5x` | `TBD` |
| **Max Compaction / Merge Pause (s)** | not measurable from outside: no merge is logged. Longest wait between two progress lines (one per ~5,000 blocks): `361` s | n/a |

### 7A.3 Electrum Query Latency & Throughput — Cold vs. Warm (Metrics 6–7)

#### Warm Cache (Throughput req/s · p50 / p99 ms)

Throughput: 8 connections, 16 requests pipelined per write (4 for the 1k–10k rows), 2 s, a Python generator (so a floor). Latency: one connection, one request at a time.

| Query | Hematite | Fulcrum |
| --- | ---: | ---: |
| `transaction.get` (random) | `235,657 req/s · 0.040 / 0.119 ms` | `19,196 req/s · 0.215 / 0.430 ms` |
| `transaction.get_merkle` | `11,888 req/s · 0.259 / 0.919 ms` | `10,121 req/s · 0.938 / 4.287 ms` |
| `scripthash.get_balance` (unused) | `343,405 req/s · 0.026 / 0.114 ms` | `111,630 req/s · 0.056 / 0.097 ms` |
| `scripthash.get_balance` (1–50 txs) | `346,835 req/s · 0.028 / 0.084 ms` | `111,461 req/s · 0.060 / 0.107 ms` |
| `scripthash.get_balance` (100–500 txs) | `318,444 req/s · 0.036 / 0.089 ms` | `110,692 req/s · 0.063 / 0.103 ms` |
| `scripthash.get_balance` (1k–10k txs) | `126,243 req/s · 0.036 / 0.116 ms` | `92,288 req/s · 0.061 / 0.679 ms` |
| `scripthash.get_history` (1–50 txs) | `326,197 req/s · 0.031 / 0.101 ms` | `60,014 req/s · 0.052 / 0.127 ms` |
| `scripthash.get_history` (100–500 txs) | `40,763 req/s · 0.084 / 0.176 ms` | `2,254 req/s · 0.305 / 0.646 ms` |
| `scripthash.get_history` (1k–10k txs) | `4,552 req/s · 4.317 / 2118.817 ms` | `166 req/s · 2.718 / 8.201 ms` |
| `scripthash.listunspent` (100–500 txs) | `26,643 req/s · 0.073 / 0.188 ms` | `60,443 req/s · 0.061 / 0.417 ms` |
| `scripthash.listunspent` (1k–10k txs) | `7,509 req/s · 0.276 / 2.087 ms` | `2,242 req/s · 0.123 / 9.733 ms` |
| `block.header` | `483,701 req/s · 0.023 / 0.045 ms` | `116,785 req/s · 0.048 / 0.086 ms` |
| `headers.subscribe` | `441,862 req/s · 0.022 / 0.079 ms` | `320,534 req/s · 0.033 / 0.110 ms` |
| `estimatefee` | `440,402 req/s · 0.023 / 0.078 ms` | `23,654 req/s · 0.133 / 0.490 ms` |

Notes: Fulcrum answers `transaction.get` and `get_merkle` by asking Bitcoin Core; Hematite reads the block files itself. The Hematite p99 of
`get_history (1k–10k)` is one first read of pages that had left memory (2.1 s); the same call repeated takes 2 to 20 ms.

#### Cold Cache (p50 / p95 / p99 ms)

"Cold" = scripts and transactions drawn fresh, never asked before by any test; the page cache was NOT purged (that needs root).

| Query | Hematite | Fulcrum |
| --- | ---: | ---: |
| `transaction.get` (random) | `2.4 / 3.7 / 4.6 (n=221)` | `3.7 / 8.2 / 9.6 (n=220)` |
| `scripthash.get_balance` (1–50 txs) | `3.4 / 5.5 / 5.8 (n=124)` | `1.6 / 2.0 / 2.3 (n=124)` |
| `scripthash.get_history` (1–50 txs) | `3.2 / 5.7 / 7.5 (n=126)` | `2.2 / 5.8 / 8.9 (n=126)` |
| `scripthash.get_history` (51–500 txs) | `13.1 / 28.9 / 47.1 (n=27)` | `7.9 / 17.4 / 20.5 (n=27)` |
| `scripthash.get_history` (501–10k txs) | `56.2 / 496.9 / 496.9 (n=15)` | `45.2 / 170.2 / 170.2 (n=15)` |
| `scripthash.get_history` (10k–100k txs) | `372.4 / 1015.2 / 1015.2 (n=9)` | `not asked (see note)` |
| `scripthash.listunspent` (51–500 txs) | `5.8 / 12.4 / 18.1 (n=26)` | `1.7 / 7.0 / 13.5 (n=26)` |

First call against the second, scripts with 10,000 to 52,000 transactions (17 scripts): Hematite 0.07 to 2.4 s then 4 to 22 ms; Fulcrum 0.06 to 0.73 s then 14 to 53 ms.

### 7A.4 Concurrency, Live Chain, Mempool, Recovery & Stability (Metrics 8–12)

Each client: `headers.subscribe` + 20 `scripthash.subscribe`, then 2 mixed reads a second for 10 s (so throughput is the offered load, not a ceiling).

| Metric | Hematite | Fulcrum |
| --- | ---: | ---: |
| **200 clients: throughput / p99 / RAM** | 400 req/s / p50 0.19, p99 730.3, max 1996 ms / RAM: see note; 0 errors, 0 dropped | 397 req/s / p50 0.80, p99 48.5, max 134 ms / +15 MB resident; 0 errors, 0 dropped |
| **1,000 clients: throughput / p99 / RAM** | 1,999 req/s / p50 0.36, p99 3.8, max 63 ms / RAM: see note; 0 errors, 0 dropped | 2,000 req/s / p50 0.85, p99 2.9, max 10 ms / +40 MB resident; 0 errors, 0 dropped |
| **2,000 clients: throughput / p99 / RAM** | 3,999 req/s / p50 0.32, p99 1.6, max 9 ms / RAM: see note; 0 errors, 0 dropped | not run (it is in daily use on this machine; stopped at 1,000) |
| **5,000 clients: throughput / p99 / RAM** | 9,999 req/s / p50 0.29, p99 90.2, max 303 ms / RAM: see note; 0 errors, 0 dropped | not run (it is in daily use on this machine; stopped at 1,000) |
| **Memory per client** | on mainnet its resident memory is mapped index pages (5 to 25 GB, moving with what was read), so a per-client figure cannot be read there. Regtest, same build: 12,000 idle connections +29 MB; 2,000,000 subscriptions on 40 connections about 650 MB, back to 40 MB a minute after they leave | see the rows above |
| **New block -> tip updated (median / p95 / max ms)** | `198` / `862` / `26296` over 149 live blocks (after Bitcoin Core's ZMQ `hashblock`). The maximum is one block (982,385) that arrived two minutes into a nightly database build on the same machine and drive (load average 66; Fulcrum took `7126` on it); the next slowest was `3191` | `1255` / `2358` / `7126` (no ZMQ: it polls every 2 s) |
| **New block -> all 200 clients notified (ms)** | last client median `199`, max `26759` (the same block); first-to-last spread median `3.2`, p95 `8.1`, over 100 ms on `3` of 149 blocks (max `3164`) | not run (one client) |
| **Initial mempool ingest time (s) @ N txs** | inside the restart times below: about 2,900 and 3,100 transactions in the node's mempool at the two starts | `TBD` |
| **Unconfirmed tx/history lookup p99 (ms)** | mainnet, 160 transactions timed from Bitcoin Core's ZMQ `rawtx`, median / p99 / max: listed under its output's script (`scripthash.get_mempool`) after `133` / `259` / `269`; returned by `transaction.get` after `133` / `258` / `269`. Regtest: a new transaction is in `get_history` 0.06 s after the node has it, a replacement (RBF) after 0.13 s | listed under its script after `1107` / `2029` / `2033` (no ZMQ here: it polls the node's mempool every 2 s); `transaction.get` `2` / `11` / `11`, but Fulcrum hands an unknown txid on to the node, so that is the node's time |
| **Clean restart time to ready (s)** | `about 6.3` on the full index: process start to the first Electrum answer, after 12 h of running (start line 14:14:31Z, serving 14:14:37.3Z). There is no clean shutdown: every signal kills it (exit by signal within 11 ms) | `TBD` (in daily use on this machine; not restarted for this) |
| **Crash (`SIGKILL`) recovery time (s) & valid?** | mainnet: `about 1.2` from the supervisor's restart to the first answer (11.3 s after the kill, 10 s of it launchd's restart delay); killed between blocks, a minute after the restart above. Valid: 442 freshly drawn scripts against Bitcoin Core + the ledger afterwards, 0 mismatches. Regtest: 12 kills while blocks arrived + 20 first syncs each killed 1 to 4 times: all 32 recovered and matched the node | `TBD` |
| **Soak test duration (h) & RSS drift (%)** | `24.0` h (the watcher was restarted once, 1.5 h in, after the deliberate stop and kill above); resident memory is mapped pages (it moves with what was read: no drift figure can be read from it) | same run |
| **Soak test errors / disconnects** | `0` errors; `0` disconnects outside the two deliberate stops (201 kept connections) | `0` disconnects (1 kept connection) |
| **Soak: an idle kept connection, one ping a minute (22.4 h with no test running)** | median `0.25` ms, p95 `1.1` ms; `24` of 1,334 over 0.5 s (max `5.2` s). A new connection every 100 ms for 23 h got no answer within 2 s `5` times | median `0.37` ms, p95 `1.1` ms; `0` over 0.5 s (max `138` ms) |

Notes: Hematite's 200-client row has a median of 0.19 ms and a p99 of 730 ms (max 2.0 s). In this build a request runs to its end on its server thread, disk reads included,
so one first read of a long history holds up every other client of that thread: with 16 connections pinging every 5 ms, each cold history of 23,000 to 83,000
entries on a 17th connection (0.06 to 4.7 s) stalled one of them for its whole length. The same 16-connection load used 2 to 4 of the 4 server threads from run to run.
Fulcrum was not asked for cold histories over 10,000 entries in the cold pass (its answer for the largest scripts is hundreds of MB); the busy-script line above covers 10k to 52k.
The soak's slow pings are the same effect under a light load: 200 idle subscribed clients, one probe of five calls a minute, and the chain. About half of them fell while another program
read the drive hard, but that was also about half of the time, so the neighbours do not explain them; three of the five 2 s waits began within a second of a new block.

### 7A.5 Correctness Verification Summary

| Comparison Pair | Queries Compared | Mismatches | Known / Explained Differences |
| --- | ---: | ---: | --- |
| Hematite vs. Fulcrum (Electrum, every method) | `9,557` | `0` in data; `35` in behaviour | Histories (in order), balances, unspent lists, status hashes, raw transactions, merkle proofs, checkpoint proofs: identical. The 35: 7 are Fulcrum's (a height of 2^32 or more wraps to block 0; 2^64 gets no answer), 2 were mempool timing and equal on a second look, the rest are edge cases listed in the issue notes (batch over 20, `block.headers` checkpoint past the tip, verbose `transaction.get`, stricter parameter types) |
| Hematite vs. Fulcrum (470 drawn scripts, the calls a wallet makes) | `352` scripts, `9,947` history entries | `0` | 118 scripts were over the compare cap and not sent to both |
| Hematite vs. Fulcrum, live for 24 h (100 watched scripts' status 90 s after each block; a probe of 5 calls on a new connection each minute) | `14,716` status comparisons, `1,436` probe rounds at the same tip | `0` | 4 probe rounds fell between the two servers' tips and were not compared |
| Hematite vs. Bitcoin Core + an independent UTXO ledger | `448` scripts: `82,548` funding transactions, `19,056` spends, `6,541` unspent outputs | `0` | 22 more scripts are over `--electrum-txs-limit 100000` and were refused as designed |
| Hematite REST vs. Bitcoin Core, the ledger and its own Electrum side | `11,823` checks | `0` in data; `5` in behaviour | 4: a pay-to-anchor output is typed `unknown` (Bitcoin Core says `anchor`; blockstream.info also says `unknown`). 1: `HEAD` answers 404 |
| Hematite REST vs. blockstream.info (`/tx/:txid`, member by member, asm included) | `63` | `0` | blocks 7,294 to 982,145: segwit, taproot and pay-to-anchor included |
| Proofs rebuilt against Bitcoin Core's headers | `900` Electrum merkle branches, `300` REST `merkle-proof`, `300` `merkleblock-proof`, and the checkpoint proofs (`489` comparisons and rebuilds) | `0` | — |
| Regtest, against an index built from the node's blocks, after every fault | `60` full comparisons of about 2,000 scripts each | `0` | after 32 kills, 8 reorganizations (1 to 150 blocks), node restarts, 60,000 fuzzed requests |

### 7A.6 What this run was not

- Other services ran beside both syncs: PostgreSQL (a tablespace on the same drive, with a nightly build reading it at ~900 MB/s when Hematite started), Bitcoin Core, and the other indexer at the tip. After the sync the same drive was read by other programs at 0.5 to 0.8 GB/s for about 10 minutes of every 30, and harder for some hours each night: every latency here includes that. Fulcrum also shared its first 47 minutes with an earlier Hematite run.
- **Fulcrum was not at its best, and not as upstream ships it.** Bitcoin Core 32 answers pipelined requests on one connection about 50 ms apart (bitcoin/bitcoin #37360, a regression from v31). Fulcrum pipelines, so it ran with a local patch that keeps one request in flight per connection. On Core 31 it would be faster; unpatched on Core 32, far slower. **Pin the Bitcoin Core version in section 3.3 and say so**: it changes every indexer that syncs over RPC.
- Hematite ran inside a macOS sandbox as its own account; the drive is an external enclosure; no `purge`, no reboot, Spotlight and Time Machine do not touch the volume.
- The load generator is Python. Its throughput figures compare the two servers with each other, not with the README's (measured with another tool on a chain that fits in memory).
- No second Esplora server ran here, so REST has no speed comparison.

### 7A.7 Where the numbers come from

`sync_report.py` (telemetry.csv at 10 s + the timestamped log + block sizes), `electrum_speed.py`, `rest_speed.py`, `experiments.py`, `soak_watch.py` / `soak_report.py`, `mempool_latency.py`, `electrum_conformance.py`, `rest_conformance.py`, `verify_electrum_against_ledger.py`, `lab_tests.py` (regtest).

---

## 8. Expected Performance Bottlenecks & Hypotheses for Hematite

Based on code inspection of Hematite's current architecture (`src/`), these are the specific areas to instrument and scrutinize during full-mainnet runs:

1. **Segment Merge Stalls During Live Chain Following (`src/store.blood`, `src/merge.blood`):**
   - `MERGED_BYTES` is `32 GiB` (`34,359,738,368` bytes). As noted in `src/store.blood`, *"a merge copies everything, and no new block is indexed while it runs."*
   - On mainnet (~400–500 GB index), that yields ~12–16 top-level segments plus smaller tip segments. During IBD or when a large merge triggers, `follow_chain` blocks new-block and mempool updates until `merge_all` completes.
2. **Multi-Segment Cold-Disk Fan-Out (`src/segment.blood`, `src/index.blood`):**
   - Each segment has its own `tx_index`, `spends`, and `scripts` tables with 256-row fence pointers (`FENCE_ROWS = 256`).
   - A cold lookup for a scripthash or txid must probe every segment (potentially 15–25 segments on mainnet). Without per-segment bloom/xor filters, negative or sparse lookups can incur 1–2 random page reads **per segment** on a cold SSD.
3. **Busy Address Summary Threshold (`src/query.blood`, `src/walks.blood`):**
   - `README.md` already notes that Blockstream's electrs beats Hematite on busy addresses (204k vs. 190k req/s) because electrs caches totals after the first request, whereas Hematite only caches summaries above 10,000 entries. On mainnet, addresses with 500–9,999 entries are common and could trigger repeated scans.
4. **Mempool Polling vs. ZMQ (`src/main.blood`, `src/sync.blood`):**
   - Hematite uses `waitfornewblock` for blocks (fast), and polls `bitcoind` every `POLL_NS = 200ms` (backing off up to `MAX_PAUSE_NS = 5s` when a round is slow) for mempool sync (`sync_pool`). During heavy mainnet mempool churn (>100k txs), RPC polling overhead and `Live` mutex contention could increase tail latency.
5. **Memory-Mapped File Count & Page-Cache Pressure (`src/store.blood`, `src/node_reader.blood`):**
   - Each worker thread maps segment files and opens `blk*.dat` files (`node_files_each`). On full mainnet (~5,000+ `blk*.dat` files), file-descriptor limits and `mmap` address-space churn under cold-disk random reads should be closely monitored.
6. **Input Resolution During IBD (`src/build.blood`):**
   - Resolving `OpenInput` against prior segments on mainnet requires looking up spent outputs across hundreds of gigabytes of earlier segments; cache miss rates during Era 3–4 (2018–2026) will likely dominate IBD wall time.

---

## 9. Fairness Limitations & Missing Measurements

Document any unavoidable asymmetries transparently here as runs complete:

- **Protocol scope differences:** Hematite and Blockstream electrs serve **both** Esplora REST and Electrum, and index full spend/history metadata for REST explorer queries. `romanz/electrs`, Fulcrum, and ElectrumX are Electrum-only and store smaller indexes. Compare disk usage and IBD time with this scope difference noted.
- **`txindex=1` vs `txindex=0`:** Hematite does not need `bitcoind` `txindex=1`. If any competitor requires `txindex=1` for full feature parity, account for the extra ~70 GB disk and `bitcoind` overhead.
- **History limits:** Different servers enforce different default caps on `blockchain.scripthash.get_history` (Hematite defaults to `500`). Normalize limits for heavy-address tests or note exact limits used.
- **TLS / Proxy overhead:** All benchmarks test plain TCP on `127.0.0.1` to isolate server performance; production deployments add nginx/HAProxy or native TLS (Fulcrum supports native TLS, Hematite delegates TLS to a reverse proxy).
- **Hardware-specific caching:** Unified memory on Apple Silicon (e.g., Mac mini M6 64 GB) behaves differently under `mmap` pressure than discrete NUMA Linux servers; clearly tag results with the host platform.

---

## 10. Overall Ranking by Workload *(To Be Filled After Mainnet Runs)*

| Workload | 1st | 2nd | 3rd | Notes |
| --- | --- | --- | --- | --- |
| **Fastest Mainnet IBD** | `TBD` | `TBD` | `TBD` | |
| **Lowest Disk Footprint** | `TBD` | `TBD` | `TBD` | |
| **Lowest RAM Footprint** | `TBD` | `TBD` | `TBD` | |
| **Warm Electrum Throughput** | `TBD` | `TBD` | `TBD` | |
| **Cold-Disk Query Latency (p99)** | `TBD` | `TBD` | `TBD` | |
| **High Concurrency (1k–2k+ clients)** | `TBD` | `TBD` | `TBD` | |
| **New Block Notification Speed** | `TBD` | `TBD` | `TBD` | |
| **Mempool / Unconfirmed Queries** | `TBD` | `TBD` | `TBD` | |
| **Crash Recovery & Stability** | `TBD` | `TBD` | `TBD` | |

---

## 11. Actionable Engineering Recommendations for Hematite

> **Process:** After each mainnet benchmark run, for every category where Hematite loses to a competitor, add a root-cause analysis backed by profiling data (`sample`/`Instruments` on macOS, `perf`/`flamegraph` on Linux) and fill out the engineering proposal template below.

### Initial Candidate Improvements (Pre-Mainnet Backlog — Validate Against Measurements)

| Area | Proposed Improvement | Expected Benefit | Trade-offs | Complexity |
| --- | --- | --- | --- | --- |
| **Cold-disk lookups** | Add per-segment Bloom or Xor/Binary-Fuse filters for `tx_index`, `spends`, and `scripts` | Eliminates unnecessary random SSD page reads across ~15–25 segments for negative/sparse lookups (potential 3–10× cold p99 reduction) | ~1–2% extra disk & RAM for filters | Medium |
| **Live-chain merge pauses** | Run `merge_all` asynchronously on a background thread and swap the `Catalog` atomically via manifest | Eliminates multi-second/multi-minute indexing stalls during large segment merges | Slightly higher peak disk/CPU during merge; careful coordination with reorgs | Medium–High |
| **Busy address latency** | Lower summary caching threshold (currently 10,000 entries) or use an LRU summary cache for addresses >500 entries | Closes the gap with Blockstream electrs on medium-to-busy addresses | Small bounded RAM overhead for LRU cache | Low |
| **Mempool latency** | Optional ZMQ subscription (`--zmq-addr` is currently accepted and ignored in `src/options.blood`) for instant tx/block notifications | Faster unconfirmed tx visibility and lower `bitcoind` RPC polling load during mempool spikes | Adds ZMQ framing/reconnect handling; keep RPC fallback | Medium |
| **IBD prevout resolution** | Profile Era 3–4 `OpenInput` resolution; consider a bounded in-memory UTXO/prevout cache during IBD | Significantly faster mainnet IBD if random reads into older segments dominate | Higher configurable peak RAM during IBD (worth making opt-in like Fulcrum's `fast-sync`) | High |

### Post-Run Root-Cause & Improvement Template

*(Duplicate this block for each metric where Hematite trails a competitor)*

```markdown
#### Finding N: <Metric where Hematite lost>
- **Observed Result:** Hematite `<value>` vs. Winner `<impl>: <value>` (`<ratio>x` gap)
- **Root Cause (Code & Profile):** `<file.blood:function>`, profiler evidence
- **Proposed Fix:** <Specific design change>
- **Expected Gain:** <Quantified estimate>
- **Trade-offs:** <RAM / disk / code complexity / compatibility>
- **Implementation Complexity:** Low / Medium / High
```
