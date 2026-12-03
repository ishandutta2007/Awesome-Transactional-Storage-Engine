<div align="center">

![Awesome Transactional Storage Engines](assets/banner.svg)

<p>
  <a href="https://github.com/ishandutta2007/Awesome-Awesome-Awesome"><img src="https://img.shields.io/badge/Awesome-%E2%9C%94-blueviolet?style=flat-square&logo=github" alt="Awesome"/></a>
  <a href="https://discord.gg/jc4xtF58Ve"><img src="https://img.shields.io/badge/Discord-5865F2?style=for-the-badge&logo=discord&logoColor=white" alt="Discord" /></a>
  <a href="https://github.com/ishandutta2007/Awesome-Transactional-Storage-Engine/stargazers"><img src="https://img.shields.io/github/stars/ishandutta2007/Awesome-Transactional-Storage-Engine?style=social" alt="Stars" /></a>
  <a href="https://github.com/ishandutta2007"><img alt="GitHub followers" src="https://img.shields.io/github/followers/ishandutta2007?label=Follow" /></a>
</p>

</div>

# 🗄️ Awesome Transactional Storage Engines

## 🚀 Top Transactional Storage Engine Tools Ecosystem

**Curated List of SaaS/Managed Platforms & Open-Source GitHub Projects**  
*Focused on ACID Storage Engines, LSM-Trees, B-Trees, MVCC, Embedded Key-Value Stores & Distributed Transactional Backends*  
**Last updated: December 2026**

This repository tracks notable **SaaS/managed platforms** and **open-source projects** for **Transactional Storage Engines**. These low-level storage subsystems power modern relational databases, document stores, NewSQL clusters, and embedded applications with ACID compliance, Multi-Version Concurrency Control (MVCC), write-ahead logging (WAL), and high-throughput LSM-tree or B+Tree indexing.

**Open-source emphasis**: This list is heavily expanded with major active projects for embeddable transactional key-value engines, SQL storage backends, Rust/Go/C++ LSM and B-tree libraries, and distributed transactional storage layers — ideal for database kernel engineers, systems programmers, and infrastructure architects building high-throughput storage systems.

Contributions welcome! Open a PR to add/update entries. Keep descriptions factual and link to official sites.

---

## 📑 Table of Contents

- [📊 Sector Overview & Market Dynamics](#-sector-overview--market-dynamics)
- [☁️ SaaS / Hosted Platforms](#️-saas--hosted-platforms)
- [🛠️ Open-Source GitHub Projects](#️-open-source-github-projects)
- [🤝 How to Contribute](#-how-to-contribute)
- [💖 Support](#-support)
- [⭐ Star History](#-star-history)
- [⚠️ Disclaimer](#️-disclaimer)

---

## 📊 Sector Overview & Market Dynamics

The global database management system (DBMS) and transactional storage engine market is estimated at **$100B+ annually** (with cloud-managed OLTP/NewSQL growing at >18% CAGR). The sector is **moderately concentrated at the top**—dominated by hyperscalers (AWS, Google Cloud, Oracle) and MongoDB—while remaining **vibrantly fragmented in specialized niches** where NewSQL disruptors (CockroachDB, TiDB, YugabyteDB, PlanetScale) and embedded Rust/Go/C++ engines (RocksDB, DuckDB, SQLite, redb) compete on latency, cost-efficiency, and workload specialization.

---

## ☁️ SaaS / Hosted Platforms

*Sorted by Company Size (Market Cap / Valuation / Revenue, descending).*

| Platform | Storage Engine | Company Size (Valuation / Revenue) | Starting Tier Pricing | Free Tier Limits |
| :--- | :--- | :--- | :--- | :--- |
| **[FoundationDB (Apple / Snowflake Backends)](https://foundationdb.org)** | FoundationDB (Ordered KV) | ~$3.5T+ Market Cap / ~$390B+ Rev (Apple) | Open-source self-hosted ($0); Snowflake managed starts at $2/credit | Self-hosted: unlimited ($0 forever); Snowflake: 30-day trial with $400 credits |
| **[Amazon Aurora](https://aws.amazon.com/rds/aurora/)** | Custom Log-Structured Storage | ~$2.0T+ Market Cap / ~$100B+ AWS Rev | $0.082/hr (`db.t4g.medium`) or $0.12/ACU-hr (Serverless v2) | AWS Free Tier: 12-month trial (750 hrs/mo `db.t3.micro` + 20 GB) or Aurora DSQL 100k DPUs + 1 GB/mo |
| **[Google Cloud Spanner](https://cloud.google.com/spanner)** | Colossus / Log-Structured | ~$2.0T+ Market Cap / ~$40B+ Cloud Rev | ~$65/mo (100 Processing Units, Standard Edition) | 90-day Free Trial Instance with 10 GiB storage & 1 fixed compute block |
| **[Oracle MySQL HeatWave](https://www.oracle.com/mysql/)** | InnoDB + HeatWave | ~$450B+ Market Cap / ~$53B+ Rev | ~$0.05/hr (1 OCPU / 16 GB RAM DB System) + $0.36/hr HeatWave | OCI Always Free Tier: 1 standalone DB system, 50 GB storage, 50 GB backup forever + $300 30-day credits |
| **[MongoDB Atlas](https://www.mongodb.com/atlas)** | WiredTiger (B-Tree / MVCC) | ~$20B+ Market Cap / ~$2B+ Rev | $8/mo (Flex tier) or $57/mo (Dedicated M10) | M0 Free Forever: 512 MB storage, shared RAM/vCPU, 100 ops/sec, 10 GB/7-day transfer |
| **[CockroachDB Cloud](https://www.cockroachlabs.com)** | Pebble (Go LSM-Tree) | ~$5.0B Valuation | $0/mo Basic (pay-as-you-go $0.20/1M RUs after free quota) | Basic Free Forever: 10 GiB storage & 50M Request Units (RUs)/mo + 30-day $400 trial |
| **[TiDB Cloud](https://www.pingcap.com)** | TiKV / RocksDB (LSM-Tree) | ~$3.0B Valuation | $0/mo Starter (pay-as-you-go $0.10/1M RUs after free quota) | Starter Free Forever: up to 5 instances, 5 GiB row + 5 GiB columnar/instance, 50M RUs/mo each |
| **[SingleStore Helios](https://www.singlestore.com)** | Lock-free Skip-list + Columnstore | ~$1.3B+ Valuation / ~$100M+ ARR | ~$0.99/hr (on-demand baseline dedicated compute) | Free Shared Tier forever: shared compute workspace for prototyping & vector/SQL queries |
| **[YugabyteDB Managed](https://www.yugabyte.com)** | DocDB (Customized RocksDB) | ~$1.3B Valuation | $125/vCPU/mo (Standard) / $167/vCPU/mo (Professional) | Perpetual Sandbox Tier: free shared cluster (deleted after 14 days inactivity) + trial credits |
| **[PlanetScale](https://planetscale.com)** | Vitess / InnoDB | ~$450M Valuation | $5/mo (`PS-5` single-node) or $15/mo (3-node HA) | No free forever tier; 14-day trial / $5/mo entry plan |

---

## 🛠️ Open-Source GitHub Projects

*Sorted by GitHub_Stars (descending).*

- **[DuckDB](https://github.com/duckdb/duckdb)** [![Stars](https://img.shields.io/github/stars/duckdb/duckdb?style=social&color=white)](https://github.com/duckdb/duckdb/stargazers)  
  In-process analytical SQL database featuring an ACID-compliant, MVCC-backed block storage manager with Adaptive Radix Trees (ART).

- **[LevelDB](https://github.com/google/leveldb)** [![Stars](https://img.shields.io/github/stars/google/leveldb?style=social&color=white)](https://github.com/google/leveldb/stargazers)  
  Lightweight, fast key-value storage library written at Google providing an ordered mapping from string keys to string values via LSM-trees.

- **[RocksDB](https://github.com/facebook/rocksdb)** [![Stars](https://img.shields.io/github/stars/facebook/rocksdb?style=social&color=white)](https://github.com/facebook/rocksdb/stargazers)  
  Embeddable persistent key-value store optimized for fast SSDs and flash storage, featuring column families, transactions, and tunable LSM-trees.

- **[TiKV](https://github.com/tikv/tikv)** [![Stars](https://img.shields.io/github/stars/tikv/tikv?style=social&color=white)](https://github.com/tikv/tikv/stargazers)  
  CNCF graduated distributed transactional key-value database written in Rust and backed by RocksDB and the Raft consensus algorithm.

- **[FoundationDB](https://github.com/apple/foundationdb)** [![Stars](https://img.shields.io/github/stars/apple/foundationdb?style=social&color=white)](https://github.com/apple/foundationdb/stargazers)  
  Distributed, multi-key ACID transactional key-value store engineered with deterministic simulation testing for extreme fault tolerance.

- **[BadgerDB](https://github.com/dgraph-io/badger)** [![Stars](https://img.shields.io/github/stars/dgraph-io/badger?style=social&color=white)](https://github.com/dgraph-io/badger/stargazers)  
  Embeddable, persistent, fast key-value (KV) database written in pure Go based on the WiscKey paper separating keys from values on SSDs.

- **[InnoDB (MySQL Server)](https://github.com/mysql/mysql-server)** [![Stars](https://img.shields.io/github/stars/mysql/mysql-server?style=social&color=white)](https://github.com/mysql/mysql-server/stargazers)  
  Flagship ACID-compliant transactional storage engine supporting MVCC, row-level locking, crash recovery, and foreign key integrity.

- **[Garnet (Tsavorite)](https://github.com/microsoft/garnet)** [![Stars](https://img.shields.io/github/stars/microsoft/garnet?style=social&color=white)](https://github.com/microsoft/garnet/stargazers)  
  Microsoft's high-performance cache-store incorporating Tsavorite, a log-structured transactional storage engine.

- **[SQLite (WAL & B-Tree Engine)](https://github.com/sqlite/sqlite)** [![Stars](https://img.shields.io/github/stars/sqlite/sqlite?style=social&color=white)](https://github.com/sqlite/sqlite/stargazers)  
  Ubiquitous self-contained, serverless, zero-configuration transactional SQL database engine with atomic commit and rollback.

- **[bbolt (etcd BoltDB)](https://github.com/etcd-io/bbolt)** [![Stars](https://img.shields.io/github/stars/etcd-io/bbolt?style=social&color=white)](https://github.com/etcd-io/bbolt/stargazers)  
  Embedded, pure-Go ACID key-value store utilizing copy-on-write B+Trees, serving as the transactional storage engine behind etcd and Kubernetes.

- **[sled](https://github.com/spacejam/sled)** [![Stars](https://img.shields.io/github/stars/spacejam/sled?style=social&color=white)](https://github.com/spacejam/sled/stargazers)  
  Modern embedded transactional database engine written in pure Rust combining lock-free trees, B-link trees, and log-structured storage.

- **[Pebble](https://github.com/cockroachdb/pebble)** [![Stars](https://img.shields.io/github/stars/cockroachdb/pebble?style=social&color=white)](https://github.com/cockroachdb/pebble/stargazers)  
  RocksDB-inspired key-value storage engine written natively in Go for CockroachDB, optimized for high-concurrency transactional workloads.

- **[redb](https://github.com/cberner/redb)** [![Stars](https://img.shields.io/github/stars/cberner/redb?style=social&color=white)](https://github.com/cberner/redb/stargazers)  
  Simple, portable, high-performance ACID-compliant embedded key-value store written in pure Rust inspired by LMDB's copy-on-write B-trees.

- **[RoseDB](https://github.com/rosedblabs/rosedb)** [![Stars](https://img.shields.io/github/stars/rosedblabs/rosedb?style=social&color=white)](https://github.com/rosedblabs/rosedb/stargazers)  
  Lightweight, fast, and reliable key-value storage engine written in Go based on the Bitcask storage model with WAL.

- **[SlateDB](https://github.com/slatedb/slatedb)** [![Stars](https://img.shields.io/github/stars/slatedb/slatedb?style=social&color=white)](https://github.com/slatedb/slatedb/stargazers)  
  Embedded storage engine built as an LSM-tree on top of object storage (S3, GCS, Azure Blob) written in Rust.

- **[NutsDB](https://github.com/nutsdb/nutsdb)** [![Stars](https://img.shields.io/github/stars/nutsdb/nutsdb?style=social&color=white)](https://github.com/nutsdb/nutsdb/stargazers)  
  Simple, fast, embeddable, persistent key/value store written in pure Go supporting ACID transactions and Bitcask-style indexing.

- **[LMDB (Lightning Memory-Mapped Database)](https://github.com/LMDB/lmdb)** [![Stars](https://img.shields.io/github/stars/LMDB/lmdb?style=social&color=white)](https://github.com/LMDB/lmdb/stargazers)  
  Ultra-fast, zero-copy B+Tree transactional key-value store utilizing OS memory-mapped files with lock-free MVCC readers.

- **[MyRocks](https://github.com/facebook/mysql-5.6)** [![Stars](https://img.shields.io/github/stars/facebook/mysql-5.6?style=social&color=white)](https://github.com/facebook/mysql-5.6/stargazers)  
  Open-source storage engine integrating RocksDB into MySQL/Percona/MariaDB to achieve superior storage compression and write efficiency over InnoDB.

- **[fjall](https://github.com/fjall-rs/fjall)** [![Stars](https://img.shields.io/github/stars/fjall-rs/fjall?style=social&color=white)](https://github.com/fjall-rs/fjall/stargazers)  
  Embeddable, RocksDB-inspired LSM-tree key-value storage engine written in safe Rust with keyspace isolation and snapshot reads.

- **[WiredTiger](https://github.com/wiredtiger/wiredtiger)** [![Stars](https://img.shields.io/github/stars/wiredtiger/wiredtiger?style=social&color=white)](https://github.com/wiredtiger/wiredtiger/stargazers)  
  High-performance, extensible open-source B-tree and LSM transactional storage engine serving as the default storage engine for MongoDB.

- **[UnQLite](https://github.com/symisc/unqlite)** [![Stars](https://img.shields.io/github/stars/symisc/unqlite?style=social&color=white)](https://github.com/symisc/unqlite/stargazers)  
  Embeddable, zero-configuration transactional NoSQL and key-value storage library in C.

- **[TerarkDB](https://github.com/bytedance/terarkdb)** [![Stars](https://img.shields.io/github/stars/bytedance/terarkdb?style=social&color=white)](https://github.com/bytedance/terarkdb/stargazers)  
  RocksDB-compatible storage optimized with succinct data structures for ultra-high compression and point lookups.

- **[MDBX (libmdbx)](https://github.com/erthink/libmdbx)** [![Stars](https://img.shields.io/github/stars/erthink/libmdbx?style=social&color=white)](https://github.com/erthink/libmdbx/stargazers)  
  Extremely fast, compact, embedded transactional B+Tree key-value database derived from LMDB with improved space reclamation and safety checks.

- **[ForestDB](https://github.com/couchbase/forestdb)** [![Stars](https://img.shields.io/github/stars/couchbase/forestdb?style=social&color=white)](https://github.com/couchbase/forestdb/stargazers)  
  Fast key-value storage engine developed by Couchbase utilizing a Hierarchical B+-Tree Trie (HB+-Trie) structure for efficient indexing and MVCC.

- **[Speedb](https://github.com/speedb-io/speedb)** [![Stars](https://img.shields.io/github/stars/speedb-io/speedb?style=social&color=white)](https://github.com/speedb-io/speedb/stargazers)  
  High-performance, drop-in RocksDB-compatible open-source storage engine with reduced write/space amplification.

- **[SurrealKV](https://github.com/surrealdb/surrealkv)** [![Stars](https://img.shields.io/github/stars/surrealdb/surrealkv?style=social&color=white)](https://github.com/surrealdb/surrealkv/stargazers)  
  Versioned, low-level ACID transactional key-value storage engine written in Rust featuring immutable history and MVCC snapshot isolation.

- **[Raft Engine](https://github.com/tikv/raft-engine)** [![Stars](https://img.shields.io/github/stars/tikv/raft-engine?style=social&color=white)](https://github.com/tikv/raft-engine/stargazers)  
  Log-structured embedded storage engine in Rust specifically optimized for storing multi-Raft logs with low write amplification.

- **[TokuDB (PerconaFT Fractal Tree)](https://github.com/percona/PerconaFT)** [![Stars](https://img.shields.io/github/stars/percona/PerconaFT?style=social&color=white)](https://github.com/percona/PerconaFT/stargazers)  
  High-compression, write-optimized transactional storage engine built on Fractal Tree indexing to eliminate B-tree random I/O bottlenecks.

**🧩 Frameworks for building custom systems**: Combine **RocksDB** or **fjall** (LSM-tree persistence), **LMDB** or **redb** (zero-copy B+Tree reads), **Raft / OpenRaft** (distributed consensus), and **Jepsen / FoundationDB deterministic simulation** (correctness verification) to build resilient transactional databases.

---

## 🤝 How to Contribute

1. Fork the repo.
2. Add/edit entries in `README.md` (follow existing format).
3. Include: name, link, 1–2 sentence description, and whether it's SaaS or open-source.
4. Submit PR with a short explanation.

⭐ Star the repo if you find it useful!

---

## 💖 Support

Thank you for exploring **Awesome Transactional Storage Engines**! If you find this curated list helpful:
- ⭐ **Star** this repository
- 🍴 **Fork** it to customize or contribute
- 📢 **Share** it with fellow database engineers and systems programmers
- ☕ **Buy me a coffee** via the [GitHub Sponsor Dashboard](https://github.com/sponsors/ishandutta2007)

---

## ⭐ Star History

[![Star History Chart](https://star-history.dera.page/svg?repos=ishandutta2007/Awesome-Transactional-Storage-Engine&type=date&legend=top-left)](https://star-history.dera.page/#ishandutta2007/Awesome-Transactional-Storage-Engine&type=date&legend=top-left)
[![Star History Chart](https://www.star-history.com/svg?repos=ishandutta2007/Awesome-Transactional-Storage-Engine&type=date&legend=top-left)](https://www.star-history.com/#ishandutta2007/Awesome-Transactional-Storage-Engine&type=date&legend=top-left)

---

## ⚠️ Disclaimer

- This is a **community-curated** list — not exhaustive and not an endorsement.
- Transactional storage engines sit at the lowest persistence layer; durability guarantees depend heavily on OS `fsync` behavior, filesystem configuration, and hardware write-cache settings.
- Production deployments require thorough crash-recovery testing, compaction tuning, backup/snapshot automation, and Jepsen-style consistency verification.

---

**Made for database kernel engineers, distributed systems developers, storage architects, and low-level programmers.**  
Let's make transactional storage engines more open, durable, and performant.
