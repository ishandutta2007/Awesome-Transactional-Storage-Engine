# Awesome-Transactional-Storage-Engine

# Top Transactional Storage Engine Tools Ecosystem

**Curated List of SaaS/Managed Platforms & Open-Source GitHub Projects**  
*Focused on ACID Storage Engines, LSM-Trees, B-Trees, MVCC, Embedded Key-Value Stores & Distributed Transactional Backends*  
**Last updated: December 2026**

This repository tracks notable **SaaS/managed platforms** and **open-source projects** for **Transactional Storage Engines**. These low-level storage subsystems power modern relational databases, document stores, NewSQL clusters, and embedded applications with ACID compliance, Multi-Version Concurrency Control (MVCC), write-ahead logging (WAL), and high-throughput LSM-tree or B+Tree indexing.

**Examples** include MongoDB WiredTiger Storage Engine, RocksDB, InnoDB, LMDB, LevelDB, Pebble, BadgerDB, ForestDB, TokuDB, and WiredTiger (the category leaders).

**Open-source emphasis**: This section is heavily expanded with every major active project for embeddable transactional key-value engines, SQL storage backends, Rust/Go/C++ LSM and B-tree libraries, and distributed transactional storage layers — ideal for database kernel engineers, systems programmers, and infrastructure architects building high-throughput storage systems.

Contributions welcome! Open a PR to add/update entries. Keep descriptions factual and link to official sites.

## Table of Contents
- [SaaS/Hosted Platforms](#saashosted-platforms)
- [Open-Source GitHub Projects](#open-source-github-projects)
- [How to Contribute](#how-to-contribute)
- [Disclaimer](#disclaimer)

## SaaS/Hosted Platforms

- **[MongoDB Atlas (WiredTiger Engine)](https://mongodb.com)**  
  Managed multi-cloud document database powered by the WiredTiger transactional storage engine featuring document-level concurrency, MVCC, and snappy/zstd compression.

- **[CockroachDB Cloud (Pebble Engine)](https://cockroachlabs.com)**  
  Distributed SQL-as-a-Service built on Pebble, a RocksDB-inspired Go storage engine delivering serializable ACID transactions and geo-partitioned replication.

- **[TiDB Cloud (TiKV / RocksDB)](https://pingcap.com)**  
  Managed distributed HTAP database backed by TiKV and RocksDB for Raft-replicated, multi-node ACID transactions at scale.

- **[PlanetScale (Vitess / InnoDB)](https://planetscale.com)**  
  Serverless MySQL-compatible database platform built on Vitess and the InnoDB transactional storage engine with non-blocking schema changes.

- **[YugabyteDB Managed (DocDB / RocksDB)](https://yugabyte.com)**  
  Managed distributed PostgreSQL-compatible database utilizing DocDB, a customized RocksDB-based transactional storage layer with hybrid logical clocks.

- **[Amazon Aurora (Transactional Storage Subsystem)](https://amazon.com)**  
  Cloud-native relational database engine separating compute from a log-structured, quorum-replicated distributed transactional storage layer.

- **[Google Cloud Spanner](https://google.com)**  
  Globally distributed, strongly consistent relational database service backed by TrueTime and log-structured storage for external consistency.

- **[FoundationDB (Apple / Snowflake Managed Backends)](https://foundationdb.org)**  
  Distributed, ordered transactional key-value store serving as the foundational storage layer for major cloud data and metadata platforms.

- **[SingleStore Helios](https://singlestore.com)**  
  Cloud-native distributed SQL database combining lock-free in-memory skip-list indexes with disk-backed transactional columnstore storage.

- **[Oracle MySQL HeatWave (InnoDB)](https://oracle.com)**  
  Managed MySQL cloud service utilizing InnoDB for OLTP ACID transactions paired with an in-memory query accelerator.


## Open-Source GitHub Projects

- **[WiredTiger](https://github.com)**  
  High-performance, extensible open-source B-tree and LSM transactional storage engine serving as the default storage engine for MongoDB.

- **[RocksDB](https://github.com)**  
  Embeddable persistent key-value store optimized for fast SSDs and flash storage, featuring column families, transactions, and tunable LSM-trees.

- **[InnoDB (MySQL / MariaDB Storage Engine)](https://github.com)**  
  Flagship ACID-compliant transactional storage engine supporting MVCC, row-level locking, crash recovery, and foreign key integrity.

- **[LMDB (Lightning Memory-Mapped Database)](https://github.com)**  
  Ultra-fast, zero-copy B+Tree transactional key-value store utilizing OS memory-mapped files with lock-free MVCC readers.

- **[LevelDB](https://github.com)**  
  Lightweight, fast key-value storage library written at Google providing an ordered mapping from string keys to string values via LSM-trees.

- **[Pebble](https://github.com)**  
  RocksDB-inspired key-value storage engine written natively in Go for CockroachDB, optimized for high-concurrency transactional workloads.

- **[BadgerDB](https://github.com)**  
  Embeddable, persistent, fast key-value (KV) database written in pure Go based on the WiscKey paper separating keys from values on SSDs.

- **[ForestDB](https://github.com)**  
  Fast key-value storage engine developed by Couchbase utilizing a Hierarchical B+-Tree Trie (HB+-Trie) structure for efficient indexing and MVCC.

- **[TokuDB (PerconaFT Fractal Tree)](https://github.com)**  
  High-compression, write-optimized transactional storage engine built on Fractal Tree indexing to eliminate B-tree random I/O bottlenecks.

- **[MyRocks](https://github.com)**  
  Open-source storage engine integrating RocksDB into MySQL/Percona/MariaDB to achieve superior storage compression and write efficiency over InnoDB.

- **[sled](https://github.com)**  
  Modern embedded transactional database engine written in pure Rust combining lock-free trees, B-link trees, and log-structured storage.

- **[fjall](https://github.com)**  
  Embeddable, RocksDB-inspired LSM-tree key-value storage engine written in safe Rust with keyspace isolation and snapshot reads.

- **[redb](https://github.com)**  
  Simple, portable, high-performance ACID-compliant embedded key-value store written in pure Rust inspired by LMDB's copy-on-write B-trees.

- **[SurrealKV](https://github.com)**  
  Versioned, low-level ACID transactional key-value storage engine written in Rust featuring immutable history and MVCC snapshot isolation.

- **[FoundationDB](https://github.com)**  
  Distributed, multi-key ACID transactional key-value store engineered with deterministic simulation testing for extreme fault tolerance.

- **[TiKV](https://github.com)**  
  CNCF graduated distributed transactional key-value database written in Rust and backed by RocksDB and the Raft consensus algorithm.

- **[bbolt (etcd BoltDB)](https://github.com)**  
  Embedded, pure-Go ACID key-value store utilizing copy-on-write B+Trees, serving as the transactional storage engine behind etcd and Kubernetes.

- **[SQLite (WAL & B-Tree Engine)](https://github.com)**  
  Ubiquitous self-contained, serverless, zero-configuration transactional SQL database engine with atomic commit and rollback.

- **[DuckDB (Storage & ART Index Engine)](https://github.com)**  
  In-process analytical SQL database featuring an ACID-compliant, MVCC-backed block storage manager with Adaptive Radix Trees (ART).

- **[MDBX (libmdbx)](https://github.com)**  
  Extremely fast, compact, embedded transactional B+Tree key-value database derived from LMDB with improved space reclamation and safety checks.

### Additional Strong Open-Source Options

- **[Speedb](https://github.com)** as a high-performance, drop-in RocksDB-compatible open-source storage engine with reduced write/space amplification.
- **[TerarkDB](https://github.com)** for RocksDB-compatible storage optimized with succinct data structures for ultra-high compression and point lookups.
- **[UnQLite](https://github.com)** for an embeddable, zero-configuration transactional NoSQL and key-value storage library in C.
- **[Tkrzw](https://github.com)** for a modern C++ set of DBM-style transactional hash, tree, and skip-list storage engines.
- **[Garnet](https://github.com)** for Microsoft's high-performance cache-store incorporating Tsavorite, a log-structured transactional storage engine.

**Frameworks for building custom systems**: Combine **RocksDB** or **fjall** (LSM-tree persistence), **LMDB** or **redb** (zero-copy B+Tree reads), **Raft / OpenRaft** (distributed consensus), and **Jepsen / FoundationDB deterministic simulation** (correctness verification) to build resilient transactional databases.

## How to Contribute

1. Fork the repo.
2. Add/edit entries in `README.md` (follow existing format).
3. Include: name, link, 1–2 sentence description, and whether it's SaaS or open-source.
4. Submit PR with a short explanation.

Star the repo if you find it useful!

## Disclaimer

- This is a **community-curated** list — not exhaustive and not an endorsement.
- Transactional storage engines sit at the lowest persistence layer; durability guarantees depend heavily on OS `fsync` behavior, filesystem configuration, and hardware write-cache settings.
- Production deployments require thorough crash-recovery testing, compaction tuning, backup/snapshot automation, and Jepsen-style consistency verification.

---

**Made for database kernel engineers, distributed systems developers, storage architects, and low-level programmers.**  
Let's make transactional storage engines more open, durable, and performant.
