# IRIS

IRIS is a thread-per-core C++ gateway built for the TechEmpower benchmark.

## Design

* One worker thread per core, each with its own `epoll`/`kqueue` loop and a
  `SO_REUSEPORT` listener (CBPF cpu-affine steering on Linux).
* Zero-allocation steady state: fixed per-connection buffers, no per-request
  heap traffic.
* Precomputed / JIT-serialized responses for `/plaintext` and `/json`.
* Async pipelined libpq for the database routes, with binary parameters and
  binary results (single round-trip `/db` and `/fortunes`; pipelined fan-out
  for `/queries` and `/updates`).
* In-process world cache for `/cached-queries`.

## Source

The gateway source lives in a single repository (AGPL-3.0):
<https://github.com/Cobra007-star-source/IRIS> (branch `phase2-db`).
The Docker image clones it at build time; this directory carries only the
build recipe and TFB configuration.

## Routes

| Test            | URL                       |
|-----------------|---------------------------|
| JSON            | `/json`                   |
| Plaintext       | `/plaintext`              |
| Single query    | `/db`                     |
| Multiple query  | `/queries?queries=`       |
| Updates         | `/updates?queries=`       |
| Fortunes        | `/fortunes`               |
| Cached query    | `/cached-queries?count=`  |

## Server

The gateway binds `:8080` and reads the database DSN from `IRIS_DB`
(`host=tfb-database ...`). Workers default to one per core; the DB pool is
16 connections per worker (`--db-pool 16`).
