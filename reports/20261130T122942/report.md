# jero-benchmarks — run `20261130T122942`

_Generated 2026-11-30T14:26:24+00:00_

**Per-core results:** every framework, in every language, gets one pinned CPU core and one worker (Go `GOMAXPROCS=1`; the JVM's JIT and GC share the same core).

## Run configuration

| | |
| --- | --- |
| **Run ID** | `20261130T122942` |
| **Created** | 2026-11-30 12:31:12 UTC |
| **Host** | ip-172-31-24-82.eu-central-1.compute.internal |
| **AWS region** | eu-central-1 |
| **EC2 instance type** | c9g.2xlarge |
| **EC2 AMI** | `ami-0f7d895aa37851cb2` |
| **Commit** | [`b35266ee4176`](https://github.com/RogerThomas/api-benchmarks/commit/b35266ee41768eb44bf35c23f0c028b85b19eb64) |
| **Images** | `blacksheep-2026.11.30.01`, `django-bolt-2026.11.30.01`, `elysia-2026.11.30.01`, `fastapi-2026.11.30.01`, `flask-2026.11.30.01`, `gin-2026.11.30.01`, `jero-2026.11.30.01`, `litestar-2026.11.30.01`, `postgres-2026.11.30.01`, `runner-2026.11.30.01`, `spring-boot-2026.11.30.01`, `upstream-2026.11.30.01` |
| **Load generator** | wrk |
| **Connections** | 128 |
| **Duration per attempt** | 60s |
| **Best of** | 3 |
| **Server workers** | 1 |
| **Python server** | peregrine |
| **Event loop** | uvloop |
| **Frameworks** | blacksheep, django-bolt, elysia, fastapi, flask, gin, jero, litestar, spring-boot |
| **Results backend** | TaglyDB |

## Results

![jero-benchmarks results grid](chart.svg)

### 1 - GET /info

| Framework | req/s | vs | mean | vs | p99 | vs | succ% | memPk | memAv | cpuAv | cpuPk | cpu ~ | mem ~ |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| elysia | ~153.3k | x1.54 | 0.83ms | x1.53 | 1.35ms | x0.98 | 100.00 | 20M | 20M | 101% | 102% | ▇▇▇▇▇▇▇█▇▇▇▇▇▇▇▇ | ▇▇▇▇▇▇▇▇▇▇▇▇█▇▇▇ |
| jero | ~99.6k | x1.00 | 1.28ms | x1.00 | 1.32ms | x1.00 | 100.00 | 40M | 40M | 97% | 101% | ▇█▇▇▇▇▇▇▇▇▇▇▇▇▇▄ | ▇▇▇▇▇▇█▇▇▇▇▇▇▇▇▇ |
| django-bolt | ~91.7k | x0.92 | 1.39ms | x0.92 | 1.42ms | x0.93 | 100.00 | 68M | 68M | 98% | 103% | ▇▇▇▇█▇▇▇▇▇▇▇▇▇▇▄ | █▇▇▇▇▇▇▇▇▇▇▇▇▇▇▇ |
| gin | ~85.6k | x0.86 | 1.50ms | x0.85 | 3.41ms | x0.39 | 100.00 | 10M | 10M | 101% | 103% | ▇▇▇▇▇▇▇▇▇▇▇▇▇▇▇█ | ███▇▇▇▇▇▇▇▇▇▇▇▇▇ |
| blacksheep | ~78.0k | x0.78 | 1.63ms | x0.78 | 1.68ms | x0.79 | 100.00 | 48M | 47M | 97% | 101% | ▇▇▇▇▇█▇▇▇▇▇▇▇▇▇▄ | ▇▇▇█▇▇▇▇▇▇▇▇▇▇▇▇ |
| litestar | ~50.2k | x0.50 | 2.53ms | x0.50 | 2.59ms | x0.51 | 100.00 | 49M | 48M | 97% | 101% | ▇▇▇▇▇▇█▇▇▇▇▇▇▇▇▄ | █▇▇▇▇▇▇▇▇▇▇▇▇▇▇▇ |
| spring-boot | ~40.9k | x0.41 | 3.12ms | x0.41 | 4.94ms | x0.27 | 100.00 | 617M | 616M | 101% | 102% | █▇▇▇▇▇▇▇▇▇▇▇▇▇▇▇ | █▇▇▇▇▇▇▇▇▇▇▇▇▇▇▇ |
| fastapi | ~31.5k | x0.32 | 4.04ms | x0.32 | 4.09ms | x0.32 | 100.00 | 53M | 53M | 100% | 101% | ▇▇▇▇▇▇▇▇▇▇▇█▇▇▇▇ | ▇▇▇▇█▇▇▇▇▇▇▇▇▇▇▇ |
| flask | ~27.9k | x0.28 | 4.58ms | x0.28 | 4.71ms | x0.28 | 100.00 | 57M | 57M | 101% | 102% | ▇█▇▇▇▇▇▇▇▇▇▇▇▇▇▇ | ███▇▇▇▇▇▇▇▇▇▇▇▇▇ |

### 2 - POST /movies (JWT)

| Framework | req/s | vs | mean | vs | p99 | vs | succ% | memPk | memAv | cpuAv | cpuPk | cpu ~ | mem ~ |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| jero | ~83.8k | x1.00 | 1.51ms | x1.00 | 1.57ms | x1.00 | 100.00 | 40M | 40M | 97% | 102% | ▇▇▇▇▇█▇▇▇▇▇▇▇▇▇▄ | ▇▇▇▇▇█▇▇▇▇▇▇▇▇▇▇ |
| django-bolt | ~82.3k | x0.98 | 1.55ms | x0.98 | 1.59ms | x0.99 | 100.00 | 70M | 69M | 98% | 103% | ▇▇▇▇▇▇▇█▇▇▇▇▇▇▇▄ | █▇▇▇▇▇▇▇▇▇▇▇▇▇▇▇ |
| gin | ~52.5k | x0.63 | 2.44ms | x0.62 | 5.19ms | x0.30 | 100.00 | 11M | 10M | 101% | 102% | ▇▇▇▇▇▇▇▇▇▇▇▇█▇▇▇ | ▇▇▇█▇▇▇▇▇▇▇▇▇▇▇▇ |
| elysia | ~49.8k | x0.59 | 2.56ms | x0.59 | 4.59ms | x0.34 | 100.00 | 29M | 28M | 100% | 102% | █▇▇▇▇▇▇▇▇▇▇▇▇▇▇▇ | ▇█▇▇▇▇▇▇▇▇▇▇▇▇▇▇ |
| blacksheep | ~35.5k | x0.42 | 3.59ms | x0.42 | 3.65ms | x0.43 | 100.00 | 48M | 47M | 100% | 102% | ▇▇▇▇▇█▇▇▇▇▇▇▇▇▇▇ | █▇▇▇▇▇▇▇▇▇▇▇▇▇▇▇ |
| litestar | ~28.6k | x0.34 | 4.45ms | x0.34 | 4.54ms | x0.35 | 100.00 | 49M | 49M | 100% | 101% | ▇▇▇█▇▇▇▇▇▇▇▇▇▇▇▇ | █▇▇▇▇▇▇▇▇▇▇▇▇▇▇▇ |
| spring-boot | ~27.0k | x0.32 | 4.73ms | x0.32 | 7.21ms | x0.22 | 100.00 | 631M | 631M | 101% | 102% | █▇▇▇▇▇▇▇▇▇▇▇▇▇▇▇ | ▇▇▇▇▇▇▇▇▇▇▇▇▇▇█▇ |
| flask | ~21.0k | x0.25 | 6.09ms | x0.25 | 6.24ms | x0.25 | 100.00 | 57M | 57M | 97% | 102% | ▇▇▇█▇▇▇▇▇▇▇▇▇▇▇▄ | ██▇▇▇▇▇▇▇▇▇▇▇▇▇▇ |
| fastapi | ~18.8k | x0.22 | 6.80ms | x0.22 | 6.89ms | x0.23 | 100.00 | 53M | 53M | 100% | 101% | ▇▇▇▇█▇▇▇▇▇▇▇▇▇▇▇ | ▇▇▇▇█▇▇▇▇▇▇▇▇▇▇▇ |

### 3 - GET proxy (upstream)

| Framework | req/s | vs | mean | vs | p99 | vs | succ% | memPk | memAv | cpuAv | cpuPk | cpu ~ | mem ~ |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| elysia | ~55.0k | x1.07 | 2.32ms | x1.06 | 3.79ms | x0.70 | 100.00 | 27M | 25M | 101% | 104% | ▇▇▇▇▇▇█▇▇▇▇▇▇▇▇▇ | ▇▇▇▇▇▇▇▇▇▇▇█▇▇▇▇ |
| jero | ~51.6k | x1.00 | 2.47ms | x1.00 | 2.67ms | x1.00 | 100.00 | 44M | 44M | 97% | 102% | ▇▇▇▇▇▇▇▇▇▇█▇▇▇▇▄ | ▇▇▇█▇▇▇▇▇▇▇▇▇▇▇▇ |
| django-bolt | ~41.8k | x0.81 | 3.06ms | x0.81 | 4.04ms | x0.66 | 100.00 | 77M | 76M | 98% | 102% | ▇▇▇▇▇▇▇▇▇▇▇▇▇█▇▄ | ▇▇█▇█▇▇▇▇▇▇▇▇▇▇▇ |
| blacksheep | ~32.9k | x0.64 | 3.87ms | x0.64 | 4.14ms | x0.64 | 100.00 | 52M | 51M | 101% | 102% | ▇▇▇▇▇▇▇▇▇▇▇▇▇▇▇█ | █▇▇▇▇▇▇▇▇▇▇▇▇▇▇▇ |
| gin | ~31.6k | x0.61 | 4.05ms | x0.61 | 7.49ms | x0.36 | 100.00 | 14M | 14M | 101% | 102% | ▇▇▇▇▇▇▇▇▇▇▇█▇▇▇▇ | ▇▇▇▇▇█▇▇▇▇▇▇▇▇▇▇ |
| litestar | ~26.9k | x0.52 | 4.76ms | x0.52 | 8.35ms | x0.32 | 100.00 | 53M | 53M | 100% | 102% | ▇▇▇▇▇▇▇▇▇▇▇▇█▇▇▇ | █▇▇▇▇▇▇▇▇▇▇▇▇▇▇▇ |
| spring-boot | ~19.5k | x0.38 | 6.56ms | x0.38 | 10.29ms | x0.26 | 100.00 | 669M | 668M | 101% | 102% | █▇▇▇▇▇▇▇▇▇▇▇▇▇▇▇ | ▇▇▇▇▇▇█▇▇▇▇▇▇▇▇▇ |
| flask | ~17.3k | x0.33 | 7.40ms | x0.33 | 7.73ms | x0.35 | 100.00 | 58M | 57M | 85% | 88% | ▇▇▇▇▇▇▇▇▇▇▇█▇▇▇▄ | █▇▇▇▇▇▇▇▇▇▇▇▇▇▇▇ |
| fastapi | ~16.5k | x0.32 | 7.79ms | x0.32 | 17.75ms | x0.15 | 100.00 | 60M | 59M | 97% | 102% | ▇▇▇▇▇▇▇▇▇▇▇▇▇▇█▄ | ▇▇▇▇█▇▇▇▇▇▇▇▇▇▇▇ |

### 4 - GET /users/me (DB)

| Framework | req/s | vs | mean | vs | p99 | vs | succ% | memPk | memAv | cpuAv | cpuPk | cpu ~ | mem ~ |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| jero | ~47.0k | x1.00 | 2.72ms | x1.00 | 3.25ms | x1.00 | 100.00 | 47M | 47M | 100% | 102% | █▇▇▇▇▇▇▇▇▇▇▇▇▇▇▇ | ▇▇▇▇▇▇▇▇▇█▇▇▇▇▇▇ |
| django-bolt | ~37.1k | x0.79 | 3.45ms | x0.79 | 4.15ms | x0.78 | 100.00 | 79M | 78M | 101% | 102% | ▇▇▇▇▇▇▇▇▇▇▇█▇▇▇▇ | ▇▇▇▇▇▇▇▇█▇▇▇▇▇▇▇ |
| gin | ~36.1k | x0.77 | 3.56ms | x0.76 | 7.85ms | x0.41 | 100.00 | 29M | 28M | 101% | 103% | ▇█▇▇▇▇▇▇▇▇▇▇▇▇▇▇ | █▇▇▇▇▇▇▇▇▇▇▇▇▇▇▇ |
| elysia | ~34.1k | x0.73 | 3.75ms | x0.72 | 7.20ms | x0.45 | 100.00 | 33M | 32M | 101% | 103% | ▇▇▇▇▇▇▇█▇▇▇▇▇▇▇▇ | ▇▇▇▇▇▇▇▇▇█▇▇▇▇▇▇ |
| blacksheep | ~31.0k | x0.66 | 4.12ms | x0.66 | 5.26ms | x0.62 | 100.00 | 55M | 55M | 100% | 102% | ▇▇▇▇▇▇▇▇█▇▇▇▇▇▇▇ | ▇▇▇▇▇▇▇▇▇▇▇▇▇▇▇█ |
| litestar | ~21.6k | x0.46 | 5.93ms | x0.46 | 8.54ms | x0.38 | 100.00 | 56M | 56M | 101% | 103% | ▇▇▇▇▇█▇▇▇▇▇▇▇▇▇▇ | ▇▇█▇▇▇▇▇▇▇▇▇▇▇▇▇ |
| spring-boot | ~20.2k | x0.43 | 6.32ms | x0.43 | 10.16ms | x0.32 | 100.00 | 680M | 680M | 101% | 104% | ▇▇▇▇▇▇▇▇▇▇▇▇▇▇█▇ | ▇▇▇▇▇▇█▇▇▇▇▇█▇▇▇ |
| fastapi | ~14.0k | x0.30 | 9.15ms | x0.30 | 19.74ms | x0.16 | 100.00 | 63M | 63M | 101% | 102% | ▇▇▇▇▇█▇▇▇▇▇▇▇▇▇▇ | ▇▇▇▇▇▇▇▇█▇▇▇▇▇▇▇ |
| flask | ~9.7k | x0.21 | 13.16ms | x0.21 | 14.64ms | x0.22 | 100.00 | 57M | 57M | 77% | 77% | ▇█▇▇▇▇▇▇▇▇▇▇▇▇▇▇ | ███▇▇▇▇▇▇▇▇▇▇▇▇▇ |

## How these results were made

**Isolation.** Exactly one framework container is ever alive at a time, alongside
the shared Postgres/upstream/load-generator infra -- brought up via `compose.base.yml`
plus that framework's own `compose.<fw>.yml`, torn down before the next framework
starts. No two frameworks ever share a core or contend for host resources.

**One worker, one core.** Every service runs exactly 1 worker (peregrine
`--workers 1`, Gin `GOMAXPROCS=1`, Bun's single JS thread, Bolt `--processes 1`),
pinned to one dedicated CPU core via `cpuset` affinity -- not a CFS quota, which
throttles a saturated container every 100ms scheduler period and adds
tail-latency stalls; affinity confines all of a framework's threads (including
GIL-releasing extensions like `msgspec`/`fastpg`) to one core with no such stalls.

**Equal resource budgets.** DB pool and outbound-HTTP pool are capped at **64**
connections for every framework/language.

**Load generator.** wrk (C) or oha (Rust), on two dedicated cores -- fast
enough that the framework, not the load generator, is what saturates.

**Best of N.** Each (framework, test) pair starts with an untimed 3s warm-up,
then runs multiple attempts; the attempt with the highest req/s is kept.

**Success %** is the share of requests that got the expected status. Before
the load, a correctness pass also checks the *body* of 100 responses (key
fields per test); if any is wrong, the whole test is reported as 0% success,
so a fast-but-wrong response can never pass as a success.

**Resource-use columns.** `memPk`/`memAv` = peak/average resident memory (MB);
`cpuAv`/`cpuPk` = average/peak CPU as % of one core (pinned via `cpuset`, so
these sit ≤100%); `cpu ~`/`mem ~` = a 0-to-max-scaled sparkline of the CPU/memory
time series during the attempt. Only the framework's own container is measured
-- Postgres and the upstream are excluded.

**Equal work, per test** -- every framework does the same task; only the
*native* tool differs:

| Framework | Language | Server | HTTP client | DB driver | Validates body (test 2) | Parses upstream (test 3) | JSON serializer |
| --- | --- | --- | --- | --- | --- | --- | --- |
| blacksheep | Python 3.15 | peregrine ASGI | lothc | fastpg | pydantic (FromJSON) | typed (pydantic) | stdlib json (BlackSheep default) |
| django-bolt | Python 3.15 | built-in Rust server | lothc | fastpg | msgspec Struct | typed (msgspec) + response re-validate | msgspec |
| elysia | Bun / TS | Bun native | fetch | Bun SQL | typebox schema | passthrough object | Bun native |
| fastapi | Python 3.15 | peregrine ASGI | lothc | fastpg | pydantic | typed (pydantic) + response-model re-validate | pydantic |
| flask | Python 3.15 | peregrine WSGI | lothc (sync) | psycopg | pydantic | typed (pydantic) | stdlib json |
| gin | Go | net/http (GOMAXPROCS=1) | net/http | pgx | ShouldBindJSON struct | typed struct | encoding/json |
| jero | Python 3.15 | peregrine ASGI | lothc | fastpg | msgspec Struct | typed (msgspec) | msgspec |
| litestar | Python 3.15 | peregrine ASGI | lothc | fastpg | msgspec Struct | typed (msgspec) | msgspec |
| spring-boot | Java 25 | embedded Tomcat, virtual threads | RestClient (Apache HttpClient5) | JdbcTemplate (HikariCP) | jakarta bean validation (record) | typed (Jackson) | Jackson |

**One deliberate exception to per-framework idiom:** Django Bolt
reaches Postgres through raw fastpg -- the same driver the rest of the async
Python fleet uses -- rather than Django's ORM, whose sync-driver-behind-an-async-facade
design would make test 4 a measurement of Django's data layer instead of the
framework. For the same reason, every JWT endpoint hand-decodes the bearer
token with ryjwt rather than using each framework's own auth integration.

**Known, intended differences** (each framework's real idiomatic behaviour, kept
rather than normalised away): the JSON serializer column (stdlib `json` is
slower than msgspec/orjson/native); FastAPI and Django Bolt additionally
re-validate the *response* against its declared model (both frameworks'
default); Elysia returns the upstream payload parsed but unvalidated;
Spring Boot's Jackson binding coerces a numeric field given
as a JSON string rather than rejecting it like pydantic/msgspec do. These are
visible here so a number is never mistaken for pure framework speed.

## Disclosure

The author of this benchmark suite is also the author of [jero](https://pypi.org/project/jero/), one of the frameworks benchmarked here, and of the libraries the Python frameworks share: [ryjwt](https://pypi.org/project/ryjwt/) (JWT), [lothc](https://pypi.org/project/lothc/) (HTTP client) and [fastpg](https://pypi.org/project/fastpg/) (Postgres; Flask uses psycopg because fastpg is async-only). Python-vs-Python results therefore compare the frameworks. Python-vs-Go/Java/Bun results also reflect these libraries versus each language's usual ones. Every measure above -- equal resource budgets, idiomatic code per framework, isolated single-framework runs, documented intended differences -- applies identically to jero and everyone else; nothing here is tuned in its favor.

---
_Generated by `export_results.py` from `results.is_best` rows in TaglyDB._