# blt — Backend Load Testing Utility

A lightweight, async HTTP load testing tool for pre-release backend validation.  
Measures **p50 / p90 / p95 / p99 latency**, **RPS**, **error rates**, and exports machine-readable results for CI pipelines.

---

## Features

| Capability | Detail |
|---|---|
| **Async concurrency** | `asyncio` + `httpx` — no threads, minimal overhead |
| **Load modes** | Fixed concurrency with optional linear ramp-up |
| **Latency metrics** | p50, p90, p95, p99, min, mean, max (ms) |
| **Error breakdown** | Timeouts, HTTP errors, exceptions — counted separately |
| **Status distribution** | Per-status-code counts globally and per endpoint |
| **Per-endpoint metrics** | p95, p99, mean, ok/total per target URL |
| **Slow request sampling** | Top-N slowest requests surfaced automatically |
| **SLO enforcement** | `--p95-slo-ms` exits with code `2` on breach (CI-friendly) |
| **Export** | JSON summary and/or CSV raw results |
| **Config file** | JSON config for repeatable benchmark definitions |
| **Container-friendly** | Single command, structured stdout, predictable exit codes |

---

## Requirements

- Python 3.10 or later
- `httpx >= 0.26.0` (installed automatically)

---

## Installation

```bash
# 1. Clone the repository
git clone https://github.com/<your-username>/backend-load-tester.git
cd backend-load-tester

# 2. Create and activate a virtual environment
python -m venv .venv
source .venv/bin/activate        # Linux / macOS
# .venv\Scripts\activate         # Windows

# 3. Install in editable mode
pip install -e .

# 4. Verify
blt --help
```

---

## Quick Start

### Single endpoint
```bash
blt run --url https://example.com/api/health --concurrency 50 --duration 30
```

### Multiple endpoints from a file
```bash
blt run --targets examples/targets.txt --concurrency 100 --duration 60 --ramp 10
```

### From a config file
```bash
blt run --config examples/sample_config.json --json-out out/summary.json
```

### POST with auth header + SLO gate
```bash
blt run \
  --url https://example.com/api/orders \
  --method POST \
  --body '{"item":"widget","qty":1}' \
  --header "Content-Type: application/json" \
  --header "Authorization: Bearer <TOKEN>" \
  --concurrency 80 --duration 45 --timeout 3 \
  --p95-slo-ms 250 \
  --json-out out/summary.json \
  --csv-out out/raw.csv
```

> **Exit codes**  
> `0` — test completed, SLO passed (or no SLO set)  
> `1` — startup / configuration error  
> `2` — test completed, p95 latency exceeded `--p95-slo-ms`  
> `130` — interrupted by user (Ctrl-C)

---

## CLI Reference

```
blt run [OPTIONS]
```

### Target options

| Flag | Default | Description |
|---|---|---|
| `--url URL` | — | Single target URL |
| `--targets FILE` | — | Path to file with one URL per line |
| `--config FILE` | — | JSON config file (see `examples/sample_config.json`) |
| `--method METHOD` | `GET` | HTTP method: GET, POST, PUT, DELETE, PATCH |
| `--header KEY:VALUE` | — | Request header (repeatable) |
| `--body STRING` | — | Request body for POST / PUT |

### Load options

| Flag | Default | Description |
|---|---|---|
| `--concurrency N` | `50` | Number of concurrent workers |
| `--duration S` | `30` | Test duration in seconds |
| `--timeout S` | `5` | Per-request timeout in seconds |
| `--ramp S` | `0` | Ramp-up period in seconds (0 = no ramp) |
| `--think S` | `0` | Pause between request loops per worker |
| `--in-flight N` | `1` | Parallel requests per worker iteration |
| `--http2` | off | Enable HTTP/2 if server supports it |
| `--no-verify-tls` | off | Disable TLS certificate verification (**not recommended**) |

### Output options

| Flag | Default | Description |
|---|---|---|
| `--json-out PATH` | — | Write JSON summary to file |
| `--csv-out PATH` | — | Write CSV raw results to file |
| `--slow-n N` | `10` | Number of slowest requests to display |
| `--p95-slo-ms MS` | — | Fail (exit 2) if p95 latency exceeds threshold |

---

## Config File Format

A JSON config provides defaults that CLI flags override.

```json
{
  "concurrency": 100,
  "duration": 60,
  "timeout": 3,
  "ramp": 10,
  "targets": [
    "https://example.com/api/health",
    "https://example.com/api/users"
  ]
}
```

---

## Output

### Console

```
============================================================
 Load Test Summary
============================================================
  Requests : 15234
  OK       : 15198
  Errors   : 36
  RPS      : 507.80

  Latency (ms):
    min  12.40
    mean 89.21
    p50  84.10
    p90  145.30
    p95  187.42
    p99  312.80
    max  1043.12

  Status codes:
    200: 15198
    503: 36

  Per-target p95 (ms)  [sorted by p95 desc]:
    GET https://example.com/api/orders
      p95 212.30 ms  |  ok 5044/5080
    GET https://example.com/api/users
      p95 176.10 ms  |  ok 5082/5082
    GET https://example.com/api/health
      p95 102.40 ms  |  ok 5072/5072

  Slowest requests:
    1043.12 ms  GET https://example.com/api/orders  [status=503]
    ...
============================================================
```

### JSON (`--json-out`)

```json
{
  "total": 15234,
  "ok": 15198,
  "errors": 36,
  "rps": 507.8,
  "latency_ms": {
    "min": 12.4,
    "mean": 89.21,
    "p50": 84.1,
    "p90": 145.3,
    "p95": 187.42,
    "p99": 312.8,
    "max": 1043.12
  },
  "status_counts": { "200": 15198, "503": 36 },
  "error_counts": { "http_status": 36 },
  "per_url": { ... },
  "slow_samples": [ ... ]
}
```

### CSV (`--csv-out`)

One row per request: `url, method, start_ns, latency_ms, status_code, ok, error_type, error_detail`

---

## Targets File Format

```
# examples/targets.txt
# Lines starting with # and blank lines are ignored.
https://example.com/api/health
https://example.com/api/users
https://example.com/api/orders
```

Workers distribute across all URLs in a round-robin pattern.

---

## CI / CD Integration

### GitHub Actions example

```yaml
- name: Load test
  run: |
    pip install -e .
    blt run \
      --url ${{ secrets.API_URL }}/health \
      --concurrency 50 --duration 30 \
      --p95-slo-ms 300 \
      --json-out results/summary.json
  # Exit code 2 automatically fails the step if SLO is breached
```

### Docker / container

```dockerfile
FROM python:3.12-slim
WORKDIR /app
COPY . .
RUN pip install -e .
ENTRYPOINT ["blt"]
```

```bash
docker run --rm blt run --url https://example.com/api/health --concurrency 50 --duration 30
```

---

## Project Structure

```
backend-load-tester/
├── README.md
├── pyproject.toml
├── src/
│   └── blt/
│       ├── __init__.py      # Package metadata
│       ├── cli.py           # Argument parsing, orchestration, exit codes
│       ├── engine.py        # Async load generation (asyncio + httpx)
│       ├── metrics.py       # Percentile computation, Summary dataclass
│       ├── models.py        # RequestSpec, ResultRow dataclasses
│       └── reporters.py     # Console, JSON, CSV output
└── examples/
    ├── targets.txt          # Sample URL list
    └── sample_config.json   # Sample config file
```

---

## Bug Fixes & Design Notes

The following issues were identified and corrected during review:

1. **Unnecessary `asyncio.Lock` in `engine.py`**  
   `asyncio` is single-threaded; list appends between `await` points are inherently safe. The lock was removed to eliminate unnecessary overhead under high concurrency.

2. **Ramp division-by-zero when `concurrency == 1`**  
   The ramp delay formula `ramp_s * (i / (concurrency - 1))` would produce a `ZeroDivisionError` with a single worker. Added a guard so ramp is skipped when `concurrency == 1`.

3. **`--config` flag undocumented and unwired**  
   `sample_config.json` implied config-file support, but no `--config` flag existed. The flag is now implemented, with CLI arguments taking precedence over config file values.

4. **Silent SLO breach**  
   When p95 exceeded `--p95-slo-ms`, the process exited with code 2 but printed nothing. A clear `SLO BREACH` message is now printed to stderr before exit.

5. **No error message when zero results collected**  
   An empty result set would cause a silent, confusing exit. A warning and exit with code 1 are now issued.

6. **No user feedback on startup**  
   The tool started silently. A brief startup line now confirms concurrency, duration, and target count before the test begins.

---

## License

MIT

---

## Running Tests

```bash
# Install dev dependencies
pip install -e ".[dev]"

# Run all tests
pytest

# Run with verbose output
pytest -v

# Run a specific test file
pytest tests/test_metrics.py -v
```

The test suite covers:

- `test_metrics.py` — percentile accuracy, summary aggregation, error counting, slow-sample ordering
- `test_models.py` — `RequestSpec` and `ResultRow` dataclass behaviour and `as_dict()` serialisation
- `test_cli.py` — argument parsing, header parsing, sentinel defaults, flag coverage
- `test_engine.py` — load generation validation, round-robin distribution, timeout/error recording (mocked HTTP)
