![Hematite banner](assets/banner.png)

<div align="center">
<h1>Hematite</h1>
<p>Esplora and Electrum server for Bitcoin, written in Blood</p>
</div>

Hematite reads blocks from Bitcoin Core, keeps its own index and serves wallets and explorers over the [Esplora REST API](https://github.com/Blockstream/esplora/blob/master/API.md) and the Electrum protocol. It is a single program written in [Blood](https://github.com/anomalyco/blood), with no other dependencies and no database.

> [!WARNING]
> This is an experiment. Blood is pre-alpha, and Hematite has only been tested on regtest and on the first 200,000 mainnet blocks, not on the full chain. Don't use it with real money.

## Getting started

### Requirements

- [Blood](https://github.com/anomalyco/blood) 0.0.23
- [Bitcoin Core](https://bitcoincore.org), not pruned (`txindex` is not needed)
- For mainnet, about 400 GB of fast disk on top of Bitcoin Core's own data. This is an estimate, because Hematite has not indexed the full chain yet.

Hematite keeps no copy of old blocks. It reads them from Bitcoin Core's `blocks` folder, so run both on the same machine, let Hematite read that folder and leave its files in place. With `--jsonrpc-import` it keeps its own copy instead, which takes about 800 GB more.

### 1. Build

```bash
blood build
```

### 2. Run

```bash
./hematite --network regtest --daemon-dir ~/.bitcoin --db-dir ./db
```

| Service | Address |
| --- | --- |
| Esplora REST | `127.0.0.1:3000` |
| Electrum | `127.0.0.1:50001` |
| Metrics | `127.0.0.1:4224` |

The options are named as in Blockstream's electrs. `./hematite --help` lists them.

### 3. Try it

```bash
curl http://127.0.0.1:3000/blocks/tip/height
```

### Going public

Put a proxy such as nginx or HAProxy in front for TLS and limits per IP address, and run Hematite under something that restarts it, such as systemd.

## Benchmark

Compared with [Blockstream's electrs](https://github.com/Blockstream/electrs) (`ef44179`) on the same machine and the same chain.

| | electrs | Hematite |
| --- | ---: | ---: |
| Time to build the index | 55.3 s | **17.2 s** |
| CPU time to build the index | 109 s | **7.6 s** |
| Peak memory while building | 6,872 MB | **2,038 MB** |
| Index on disk | 2,542 MB | **1,458 MB** |
| Memory with 1,800 Electrum clients | 882 MB | **25 MB** |
| New block reaches all 1,800 clients | 84 ms | **24 ms** |

| Requests per second | electrs | Hematite | |
| --- | ---: | ---: | ---: |
| Transaction | 121,000 | **202,000** | 1.7× |
| Merkle proof | 7,460 | **21,000** | 2.8× |
| Address | 179,000 | **213,000** | 1.2× |
| Address transactions | 68,900 | **136,000** | 2.0× |
| Busy address | **204,000** | 166,000 | 0.8× |
| Electrum history | 165,000 | **219,000** | 1.3× |
| Electrum balance | 168,000 | **218,000** | 1.3× |
| Electrum balance, busy script | **182,000** | 169,000 | 0.9× |

electrs wins on busy addresses because it stores their totals after the first request. Hematite only does that above 10,000 entries.

<details>
<summary>All requests and how this was measured</summary>

<br />

| Requests per second | electrs | Hematite | |
| --- | ---: | ---: | ---: |
| REST: transaction | 121,000 | 202,000 | 1.7× |
| REST: merkle proof | 7,460 | 21,000 | 2.8× |
| REST: address | 179,000 | 213,000 | 1.2× |
| REST: address transactions | 68,900 | 136,000 | 2.0× |
| REST: address UTXOs | 185,000 | 212,000 | 1.1× |
| REST: busy address | 204,000 | 166,000 | 0.8× |
| REST: busy address transactions | 7,930 | 19,700 | 2.5× |
| REST: busy address UTXOs | 36,300 | 29,800 | 0.8× |
| REST: block transactions | 10,300 | 26,200 | 2.5× |
| REST: tip height | 218,000 | 226,000 | 1.0× |
| Electrum: transaction | 183,000 | 218,000 | 1.2× |
| Electrum: merkle proof | 7,500 | 20,600 | 2.8× |
| Electrum: balance | 168,000 | 218,000 | 1.3× |
| Electrum: history | 165,000 | 219,000 | 1.3× |
| Electrum: history, hundreds of entries | 16,900 | 53,800 | 3.2× |
| Electrum: unspent, hundreds of entries | 83,800 | 75,800 | 0.9× |
| Electrum: balance, busy script | 182,000 | 169,000 | 0.9× |

- **Machine:** Apple M4, 10 cores, 16 GB, macOS. One server under test at a time, with nothing else heavy running.
- **Chain:** generated regtest chain of 1,500 blocks and 2.9 million transactions, 672 MB. It fits in memory, so mainnet with a cold disk will look different.
- **Index:** median of 3 runs. Hematite briefly needs up to twice the final disk space.
- **Clients:** each subscribed to headers and 20 scripts, with empty blocks. Median of 3 runs.
- **Requests:** 32 connections, warm, median of 4 to 6 runs of one second. Differences of 10% are noise.

</details>

## Compatibility

Checked against electrs, not counting the order of lists. Every difference has a known reason.

| Chain | Answers compared | Different |
| --- | ---: | ---: |
| Two regtest chains | 138,044 | 16 |
| Mainnet, blocks 0 to 200,246 | 25,467 | 40 |

On mainnet, all 40 are about two coinbases: the genesis one, which electrs doesn't serve in the light mode used here, and one that was mined twice, where Hematite names the later block, as Bitcoin Core does. The mainnet index was killed four times while it was being built.

What to expect:

- Mempool transactions are listed in the order they arrived.
- Electrum histories follow the order the protocol asks for, so status hashes can differ from electrs.
- `/address-prefix` and `/block-template` are off.
- Some low-level error texts and status codes differ.

## Development

```bash
blood check
blood test
```
