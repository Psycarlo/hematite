![Hematite banner](assets/banner.png)

<div align="center">
<h1>Hematite</h1>
<p>Esplora and Electrum server for Bitcoin, written in Blood</p>
</div>

Hematite reads blocks from Bitcoin Core, keeps its own index and serves wallets and explorers over the [Esplora REST API](https://github.com/Blockstream/esplora/blob/master/API.md) and the Electrum protocol. It is a single program written in [Blood](https://github.com/anomalyco/blood), with no other dependencies and no database.

> [!WARNING]
> This is an experiment. Blood is pre-alpha, and Hematite has only run on regtest, not on mainnet. Don't use it with real money.

## Getting started

### Requirements

- [Blood](https://github.com/anomalyco/blood) 0.0.23
- [Bitcoin Core](https://bitcoincore.org), not pruned (`txindex` is not needed)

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
| Time to build the index | 73.7 s | **29.1 s** |
| CPU time to build the index | 139 s | **10.8 s** |
| Peak memory while building | 3,349 MB | **1,371 MB** |
| Index on disk | 2,537 MB | **1,462 MB** |
| Memory with 1,800 Electrum clients | 885 MB | **26 MB** |
| New block reaches all 1,800 clients | 124 ms | **38 ms** |

| Requests per second | electrs | Hematite | |
| --- | ---: | ---: | ---: |
| Transaction | 82,000 | **167,000** | 2.0× |
| Merkle proof | 6,640 | **16,700** | 2.5× |
| Address | 147,000 | **190,000** | 1.3× |
| Address transactions | 49,600 | **97,300** | 2.0× |
| Busy address | **173,000** | 106,000 | 0.6× |
| Electrum history | 142,000 | **166,000** | 1.2× |
| Electrum balance | 141,000 | **181,000** | 1.3× |
| Electrum balance, busy script | **172,000** | 83,800 | 0.5× |

electrs wins on busy addresses because it stores their totals after the first request. Hematite adds them up each time.

<details>
<summary>All requests and how this was measured</summary>

<br />

| Requests per second | electrs | Hematite | |
| --- | ---: | ---: | ---: |
| REST: transaction | 82,000 | 167,000 | 2.0× |
| REST: merkle proof | 6,640 | 16,700 | 2.5× |
| REST: address | 147,000 | 190,000 | 1.3× |
| REST: address transactions | 49,600 | 97,300 | 2.0× |
| REST: address UTXOs | 155,000 | 177,000 | 1.1× |
| REST: busy address | 173,000 | 106,000 | 0.6× |
| REST: busy address transactions | 6,220 | 15,200 | 2.5× |
| REST: busy address UTXOs | 24,800 | 23,500 | 0.9× |
| REST: block transactions | 7,420 | 15,800 | 2.1× |
| REST: tip height | 197,000 | 212,000 | 1.1× |
| Electrum: transaction | 144,000 | 162,000 | 1.1× |
| Electrum: merkle proof | 5,820 | 14,800 | 2.5× |
| Electrum: balance | 141,000 | 181,000 | 1.3× |
| Electrum: history | 142,000 | 166,000 | 1.2× |
| Electrum: history, hundreds of entries | 14,200 | 38,600 | 2.7× |
| Electrum: unspent, hundreds of entries | 70,400 | 51,400 | 0.7× |
| Electrum: balance, busy script | 172,000 | 83,800 | 0.5× |

- **Machine:** Apple M4, 10 cores, 16 GB, macOS. One server at a time, with other programs running.
- **Chain:** generated regtest chain of 1,500 blocks and 2.9 million transactions, 672 MB. It fits in memory, so mainnet with a cold disk will look different.
- **Index:** median of 3 runs. Hematite briefly needs up to twice the final disk space.
- **Clients:** each subscribed to headers and 20 scripts, with empty blocks. Median of 2 to 4 runs.
- **Requests:** 32 connections, warm, median of 4 runs of one second. Differences of 10 to 20% are noise.

</details>

## Compatibility

Checked against electrs on two regtest chains: 16 of 138,044 answers differed, all for known reasons. What to expect:

- Mempool transactions are listed in the order they arrived.
- Electrum histories follow the order the protocol asks for, so status hashes can differ from electrs.
- `/address-prefix` and `/block-template` are off.
- Some low-level error texts and status codes differ.

## Development

```bash
blood check
blood test
```
