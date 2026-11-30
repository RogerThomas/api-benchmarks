# jero-benchmarks

Benchmarks comparing API frameworks using **idiomatic, framework-recommended code**
(no deep optimisations). The question: *how fast is each framework under best practices?*

**Results are per core:** every framework, in every language, gets one pinned CPU core
and one worker (Go `GOMAXPROCS=1`; the JVM's JIT and GC share the same core). See
[Fairness & methodology](#fairness--methodology) for why.

Everything runs inside docker. Frameworks are benched **one at a time** — for a given
run, exactly one framework container is ever alive alongside the dependent services
(Postgres, the upstream, the load-generator runner), so no two frameworks ever share a core or
contend for host resources.

> **Disclosure**: I'm also the author of [jero](https://pypi.org/project/jero/), one of
> the frameworks benchmarked here, and of the libraries the Python frameworks share:
> [ryjwt](https://pypi.org/project/ryjwt/) (JWT), [lothc](https://pypi.org/project/lothc/)
> (HTTP client) and [fastpg](https://pypi.org/project/fastpg/) (Postgres; Flask uses psycopg
> because fastpg is async-only). Because the Python frameworks share them, Python-vs-Python
> results compare the frameworks. Python-vs-Go/Java/Bun results also reflect these libraries
> versus each language's usual ones.
>
> Every measure in this repo (equal resource budgets, idiomatic code per framework,
> isolated single-framework runs, documented intended differences) applies identically to
> jero and everyone else; nothing here is tuned in its favor. Judge the methodology, not
> my word for it, and open an issue/PR if you spot a framework being shortchanged.

## Run

```bash
task bench                                     # every framework, one at a time, best-of-3
task bench -- --frameworks "jero fastapi"      # just these two, still one at a time
task bench -- --duration 30s --vus 200         # override load knobs (see: uv run yeet ./bench.py --help)
task export-results -- 20260813T120000         # re-print a past run's tables
```

`task bench` (`bench.py`) generates one **RUN_ID** — the kickoff timestamp — and, for
each name in `--frameworks`, brings up `compose.base.yml` (Postgres + the upstream + the
load-generator runner) plus that framework's own `compose.<fw>.yml`, waits for the runner to finish
every test, tears the pair back down, then moves to the next framework. Every
framework's results land in [TaglyDB](https://api.taglydb.com) tagged with the
shared RUN_ID — that's what ties a multi-framework run together. At the end, `bench.py` hands off to
`export_results.py` to print the comparison tables and write a full report — tables, a
chart SVG, exact run config (VUs/duration/AMI/region if run on EC2), and the methodology
— plus the raw underlying results as JSON, to `reports/<run_id>/`; re-run it standalone
any time with a past RUN_ID via `task export-results`.

All knobs are CLI flags only (no env-var fallback) — run `uv run yeet ./bench.py --help`
for the full list.

### Best of N

Every (framework, test) pair starts with an untimed 3s **warm-up** (so lazily-opened
clients/pools and JIT warm-up never land in a measured attempt), then runs `RUNS` times
(default **3**) — smoothing out noise — and the attempt with the highest req/s is kept.
That's what the comparison tables use; every attempt is still recorded in TaglyDB
(tagged `is_best` for the winner) for transparency.

**Load generator:** [wrk](https://github.com/wg/wrk) (C, default — what TechEmpower
uses) or [oha](https://github.com/hatoo/oha) (Rust, `--loadgen oha`), closed loop with
`--vus` connections, on two dedicated cores. On EC2 the two agreed within 1–7% on every
test (`reports/20261023T083334-{wrk,oha}`), wrk slightly higher throughout. k6 isn't used: on those two cores it saturates at
~40–50k req/s, which would cap the fastest frameworks instead of measuring them.

**Success %** is the share of requests that got the expected status. Before the load, a
correctness pass also checks the *body* of 100 responses (key fields per test, e.g.
`createdAt`, the echoed `title`, the user's `city`; see `SCENARIOS` in `loadtest/run.py`);
if any is wrong the whole test is reported as 0% success, so a fast-but-wrong response can
never pass as a success.

Other knobs (CLI flags — see `uv run yeet ./bench.py --help`): `--vus` (concurrent connections,
default 100), `--runs` (attempts per test, default 3), `--workers` (server workers per
service, default 1), `--loadgen` (`wrk` default, or `oha`),
`--frameworks`, `--tests`.

Each framework is pinned to **one dedicated CPU core / 2 GB** (compose `cpuset`); the
infra (Postgres, upstream, load-generator runner) runs on other cores. Since only one framework is
ever alive at a time, every framework gets the *same* core — there's no cross-framework
contention to pin apart (see Fairness).

At the end of a run it prints one table per test — throughput, latency, success rate,
and per-container resource use (CPU/mem + sparklines), rows sorted by req/s with
vs-jero multipliers — and every attempt is recorded in TaglyDB. It also writes a full
report (markdown, chart, raw JSON) to `reports/<run-id>/`; see
`reports/20261023T091453/report.md` for a complete one.

## Frameworks & servers

| Framework | Language | Server (1 worker) | Outbound HTTP client | DB driver |
| --- | --- | --- | --- | --- |
| jero, FastAPI, Litestar, Blacksheep | Python 3.15 | [peregrine](https://github.com/grepjava/peregrine) ASGI (uvloop) | lothc | fastpg |
| Flask | Python 3.15 | peregrine WSGI (views inline) | lothc (sync) | psycopg |
| Django Bolt | Python 3.15 | built-in Rust server (`manage.py runbolt`) | lothc | fastpg |
| Gin | Go | net/http (`GOMAXPROCS=1`) | net/http | pgx |
| Elysia | Bun / TS | Bun native | `fetch` | Bun `SQL` |
| Spring Boot | Java 25 | embedded Tomcat, virtual threads | RestClient (Apache HttpClient5) | JdbcTemplate (HikariCP) |

All apps use idiomatic, framework-recommended code (no deep optimisations). The Python
ASGI frameworks and Flask share peregrine as the server so the variable under test is the
*framework*, not the server (Django Bolt ships its own server and isn't run under
peregrine). peregrine was chosen on evidence: on identical images it beat
granian on every test, for jero (1.12–2.06×), FastAPI (1.04–1.59×) and Flask (1.31–1.43×);
see `reports/20261023T135721/`. Python ASGI apps run on uvloop. Django Bolt queries
the shared `users` table with raw fastpg — the same driver every other async framework in
this fleet uses — rather than Django's ORM or a different raw driver; either would be
doing different work than everyone else rather than a fair idiomatic difference. (Django
itself still depends on psycopg internally for its own `DATABASES` config to boot, even
though the benchmarked query path never touches it.)

The whole Python field runs **Python 3.15.2** (pinned base image). Flask stays on psycopg
because fastpg is async-only.

**Robyn** is left out for now: it doesn't support Python 3.15 yet (v0.88.0 builds against
PyO3 0.27, which stops at 3.14). On 3.14 it was close to Litestar on every test: 43.6k vs
49.2k, 26.7k vs 30.3k, 23.1k vs 26.6k and 22.1k vs 22.0k req/s on tests 1–4
(`reports/20261113T094529/`).


## Tests

1. **GET /info** — medium JSON (8 fields, varying types) + a custom `x-response-id` UUID header.
2. **POST /movies** — JWT-authenticated; validates a 5-field body, returns the movie with a
   UUID `id` and the authenticated `user`.
3. **GET /catalog** — fetches a static JSON payload from the fast Rust (axum) `upstream`
   service and returns it. Public endpoint; the service-to-service call carries a bearer
   API key the upstream verifies. With every Python framework on the same Rust-backed HTTP
   client (lothc, a typed wrapper over pyreqwest), this test differentiates *frameworks*.
4. **GET /users/me** — JWT-authenticated; id from the token, the rest from a Postgres
   `users` row.

Every JWT-authenticated endpoint (test 2, test 4) decodes the same `Authorization:
Bearer <token>` header by hand with ryjwt — including Django Bolt, whose own
`JWTAuthentication` is tied to `django.contrib.auth.User` and would be doing different
work than the rest of the fleet.

## Fairness & methodology

The goal is *idiomatic per framework*, held to equal conditions and made scrutable.

- **One framework alive at a time.** `task bench` runs each framework in its own
  `docker compose` invocation (`compose.base.yml` + that framework's `compose.<fw>.yml`),
  torn down before the next one starts. Every framework gets an identical,
  contention-free environment — the same core, the same otherwise-idle host — so
  absolute numbers are comparable both within a run *and* across separate runs, so long
  as the host itself is otherwise idle. (Running the whole fleet concurrently, one core
  each, would measure *the framework under fleet-wide contention*, a different question.)
- **Nothing else on the measured core.** Each framework's healthcheck probes every 1s
  only until it's healthy, then hourly, so no probe runs mid-bench (a Python probe starts
  a whole interpreter, so this would otherwise cost some frameworks more than others).
  Request/access logging is off everywhere.
- **One worker each.** Every service runs 1 worker: peregrine `--workers 1`, Gin
  `GOMAXPROCS=1`, Bun's single JS thread, Bolt `--processes 1`. Flask is synchronous
  (peregrine WSGI, views called inline — no `--wsgi-threads` pool). A thread sweep
  (1/2/4/8, run under granian's `--blocking-threads`) confirmed **1 is
  fastest on every test — including the I/O-bound ones**: on a single capped core the
  GIL + thread scheduling swamp any I/O-overlap benefit, so more threads only add
  overhead and memory. Flask trailing on I/O is the honest cost of the sync model on one
  core, not a handicap we imposed.
- **One *core* each — `cpuset` affinity.** `WORKERS=1` bounds worker *processes*, not
  threads: peregrine's Swift HTTP runtime and GIL-releasing extensions (`msgspec`, the
  `fastpg`/`psycopg` drivers) run on their own threads and would otherwise spread across
  cores. Each framework is pinned to a single core, which confines all its threads to
  one core — the honest apples-to-apples cap. We use affinity (`cpuset`) rather than a
  CFS quota (`cpus: "1"`) deliberately: a quota *throttles* a saturated multi-threaded
  container at each 100 ms scheduler period, adding tens-of-ms stalls to P99; affinity
  just says "run only here," so the tail stays clean. Infra (Postgres, upstream, load-generator
  runner) gets its own separate cores so it never bottlenecks the framework under test.
  **Caveat on Apple Silicon (Docker Desktop on Mac):** `cpuset` pins a container to a
  *virtual* CPU number inside the Linux VM — it does not choose which physical core that
  vCPU runs on. Apple Silicon's performance/efficiency cores are heterogeneous, and
  macOS's own hypervisor scheduler (not Linux, not cpuset) decides which physical core a
  given vCPU lands on at any moment — it can migrate between a P-core and an E-core run
  to run. So "every framework pinned to cpuset 0" does not guarantee identical silicon
  across frameworks or even across repeated attempts of the same one. This is exact only
  on bare-metal Linux with uniform cores; on Apple Silicon it's a real, unresolved source
  of noise, not something this harness currently controls for.
- **Equal resource budgets.** DB pool and outbound-HTTP pool are **64** for every
  framework/language (Python `db_pool_size` + `http_pool_size` — the latter as lothc's
  `max_connections`, one shared client config in `services/python/settings.py` — Gin
  `pgx MaxConns` + `MaxConnsPerHost`, Bun `SQL max` + `BUN_CONFIG_MAX_HTTP_REQUESTS=64`,
  Spring HikariCP + HttpClient5 pool). The Bun fetch
  cap matters beyond parity: Bun keeps a 64-connection keep-alive pool per host but does
  **not** queue overflow — beyond 64 concurrent fetches it opens one-shot connections
  that flood TIME_WAIT and exhaust the container's ephemeral ports (~28k) within
  seconds, collapsing the proxy test under sustained load. Capped, Bun queues like the
  others.
- **Equal work, per test** — every framework does the same task; only the *native* tool
  differs (documented below):

  | | Validates body (test 2) | Parses upstream (test 3) | JSON serializer |
  | --- | --- | --- | --- |
  | jero | msgspec Struct | typed (msgspec) | msgspec |
  | FastAPI | pydantic | typed (pydantic) + response-model re-validate | pydantic |
  | Litestar | msgspec Struct | typed (msgspec) | msgspec |
  | Blacksheep | pydantic (`FromJSON`) | typed (pydantic) | stdlib `json` (BlackSheep's default) |
  | Flask | pydantic | typed (pydantic) | stdlib `json` |
  | Django Bolt | msgspec Struct | typed (msgspec) + response re-validate | msgspec |
  | Gin | `ShouldBindJSON` struct | typed struct | `encoding/json` |
  | Elysia | typebox schema | passthrough object | Bun native |
  | Spring Boot | jakarta bean validation (record) | typed (Jackson) | Jackson |

  **Known, intended differences** (each framework's real idiomatic behaviour — kept, not
  normalised away): the JSON **serializer** column (stdlib json is slower than
  msgspec/orjson/native — relevant for Flask and Blacksheep, both on their framework's
  default); **FastAPI** and **Django Bolt** additionally re-validate the *response*
  against its declared model (both frameworks' default behaviour); **Elysia** returns the
  upstream payload as a parsed-but-unvalidated object; **Spring Boot**'s Jackson
  binding coerces a numeric field given as a JSON string (e.g. `"year": "2020"`) rather
  than rejecting it like pydantic/msgspec do. These are visible here so a number is never
  mistaken for pure framework speed.

### Resource use (CPU / memory)

Each run also records what the framework *cost* to hit its numbers: during every
attempt the runner polls `docker stats` (cgroup accounting) on the framework's container.
The report shows, per framework × test:

| column | meaning |
| --- | --- |
| `memPk` / `memAv` | peak / average resident memory (MB) |
| `cpuAv` / `cpuPk` | average / peak CPU, as **% of one core** |
| `cpu ~` / `mem ~` | Unicode sparkline of the CPU / memory time series (0-to-max scaled) |

Only the framework's own container is measured — **Postgres and the upstream are
excluded**, so you see each framework's own cost.

> Because every framework is pinned to one core (`cpuset`), `cpuAv`/`cpuPk` sit **≤100%**
> (one core). Near 100% means the test is CPU-bound on its core; lower means it's I/O-bound
> (e.g. test 3, waiting on the upstream). Read it alongside throughput as *what one core
> actually delivers*. (`docker stats` needs ~1–2s per sample, so runs shorter than a few
> seconds yield too few CPU samples to be meaningful — use `-s 5`+ for the CPU columns.)

## HTTP client shootout

A separate, standalone benchmark: which Python HTTP client is fastest for the outbound
call every framework makes in test 3? One core vs the `upstream` service, sequential
then concurrent, pyreqwest vs httpx2 vs aiohttp vs niquests.

```bash
task bench-http-clients                 # 10s/client, concurrency 64
task bench-http-clients -- -d 20 -c 128 # override duration / concurrency
```

Builds and tears down its own stack (`compose.http-clients.yml`) — unrelated to `task bench`.

## Adding a Python framework

1. Add a `[dependency-groups]` entry in `services/python/pyproject.toml`.
2. Add an app module `services/python/apps/<fw>_app.py` (or, for a Django-based
   framework, wire it into `services/python/django_app/`).
3. Add a stage to `services/python/Dockerfile` (`FROM base AS <fw>` →
   `uv sync --no-default-groups --group <fw>`).
4. Add `compose.<fw>.yml` (copy an existing one — e.g. `compose.jero.yml` — and swap the
   build target, service name, and any framework-specific env).
5. Bench it with `task bench -- --frameworks "... <fw>"`.

Non-Python frameworks (Go/Gin, Bun/Elysia, Java/Spring Boot) have their own `services/<fw>/` dir + Dockerfile.
