# VerteX · AI Research Assistant

VerteX searches Wikipedia, arXiv and the web concurrently, then uses a language model to write a short answer with numbered references. You can inspect the sources and see which searches failed.

[Try the demo](https://vertex-research-assistant.onrender.com/) · [Technical report](report/report.pdf) · [Slides](presentation/slides.pdf) · [Retrieval benchmark](#retrieval-benchmark)

Choose **Sample demo** to explore five example questions without an API key. This mode uses simulated sources and answers. For live research, use the [local configuration guide](#live-research).

## How it handles unreliable sources

- **One slow source.** The [orchestrator](researcher/core.py) runs searches concurrently with a deadline for each source. A timeout leaves the other results available.
- **No usable evidence.** If all sources fail, VerteX stops before asking the model to generate an answer.
- **Missing references.** [Validation](researcher/validation.py) checks citation numbers and sentence coverage. A valid reference number alone cannot establish that the source supports a claim.

## Run a sample locally

Use Python 3.12 in a fresh virtual environment. From the repository root, run:

```bash
python -m pip install -r requirements-ui.txt
python -m researcher ask "photosynthesis" --offline
python -m streamlit run researcher/web_ui.py --global.developmentMode false --browser.gatherUsageStats false
```

On Windows, [run_ui.cmd](run_ui.cmd) sets up a local environment and starts the interface. See the [Azerbaijani guide](BASLA_AZ.md) for a walkthrough.

## Retrieval benchmark

How much time does concurrent retrieval save? It depends on how much of the wait can overlap.

| Experiment | Sequential | Concurrent | Speedup |
| --- | ---: | ---: | ---: |
| [Simulated requests](artefacts/benchmark.json), three sources, median of three runs | 2.412 s | 0.802 s | 3.01× |
| [Live Wikipedia and arXiv](artefacts/live-benchmark.json), one run | 19.656 s | 19.288 s | 1.02× |

Both experiments use five questions and bypass the cache. Timings cover retrieval only. The simulation assigns 150 ms to each source, while the live run includes network variability and rate limits. One live run is too little evidence to estimate a typical speedup.

```bash
python -m researcher benchmark --offline --repeats 3 --output artefacts/benchmark.json
```

## Team

Built for AI Academy’s software engineering course. The team worked together across the implementation, with the following areas of responsibility.

| Contributor | Focus |
| --- | --- |
| [Yaqub Xəlilli](https://github.com/yagubbx) | Integration, orchestration, CLI, configuration, data models and deployment |
| [Səbuhi Xamiyev](https://github.com/KhamiyevSebuhi) | Search, provider integration, worker isolation, retries and timeouts |
| [Aqil Əsgərov](https://github.com/agilasgarli-sys) | Caching, validation, offline fixtures and Streamlit UI |

The course supplied the `ai/` package, the initial smoke tests, sample questions and `demo_ai.py`. The report and slides use the course templates. See the [original course notes](COURSE_NOTES.md) for the submission context.

## Implementation guide

[Live research](#live-research) · [Configuration](#configuration) · [Tests](#tests-and-quality) · [Docker](#docker) · [Deployment](docs/DEPLOY_RENDER.md)

## Live research

Copy `.env.example` to `.env`. Choose a supported provider/model and fill its key. `LLM_PROVIDER` supports `anthropic`, `openai`, or `gemini`; keys are `ANTHROPIC_API_KEY`, `OPENAI_API_KEY`, or `GOOGLE_API_KEY` / `GEMINI_API_KEY`. The supplied providers also support `LLM_API_KEY` as a fallback. Provider-specific model IDs are account-dependent; the example selects Gemini gemini-3.1-flash-lite, matching the verified Render configuration.

Web search supports `tavily`, `serper`, or `duckduckgo`. The first two need `TAVILY_API_KEY` or `SERPER_API_KEY`. DuckDuckGo is keyless, with its own search-library HTTP stack. For full per-HTTP transport visibility, use Tavily or Serper. The keyless adapter runs in a killable worker so its blocking thread cannot defeat the source deadline.

```bash
python -m researcher ask "What is photosynthesis and what are its main stages?"
python -m researcher ask "How do transformers handle long contexts?" --sources wiki,arxiv
python -m researcher ask "How does CRISPR-Cas9 work?" --no-cache --json
python -m researcher demo --no-cache --json --output artefacts/live-demo.json
```

An LLM key is still required when web search is keyless. Never commit `.env`. The CLI reports missing variable names without showing secret values.

## Offline demonstration

```bash
python -m researcher demo --offline --no-cache
python -m researcher ask "photosynthesis" --offline --sources wiki,arxiv
python -m researcher ask "photosynthesis" --offline --json --output artefacts/answer.json
python demo_ai.py --offline --limit 5
```

Offline mode supports the five supplied topics only. Educational snippets are authored fixtures, URLs use `example.org/offline/`, and output explicitly says **SIMULATED**. These are neither scraped sources nor current research claims. Wikipedia and arXiv payloads still pass through the unchanged real parsers; a fake web provider and fake LLM satisfy the supplied interfaces.

Example:

```text
OFFLINE DEMO: synthetic evidence; not live research.
Photosynthesis converts light energy into chemical energy ... [1].
References:
  [1] (wikipedia) SIMULATED: Photosynthesis
      https://example.org/offline/photosynthesis/wikipedia
```

`--sources` accepts a nonempty subset of `wiki,arxiv,web`. `--no-cache` bypasses both reads and writes. `--json` includes citation sources, per-source status, elapsed time and the offline flag. `--output` writes UTF-8. Exit codes: 0 success, 2 validation/provider/I/O failure, 130 interrupted.

## Architecture

```text
CLI -> Researcher -> AIService -> unchanged ai package
          |             |              |
     Cache ABC     retry wrapper   isolated synthesis
      /     \            |
    JSON   memory    shared HTTP client
                      retry transport -> per-host limiter
```

The orchestrator uses `asyncio.gather` with independent deadlines. A failed source becomes a typed outcome and a note under the references. If all sources fail, synthesis is refused. The service isolates synchronous provider work in a subprocess and kills/reaps it on timeout. Pydantic models carry values across boundaries.

The CLI validates citation numbering and requires every answer sentence to contain a valid reference. It also removes dangling markers that the supplied synthesizer leaves in answer text. These are structural checks, not a guarantee that a source logically supports a claim.

## Configuration

All application values are defined in `researcher/config.py` and shown in `.env.example`. Existing shell values override `.env` values.

| Variable | Default | Meaning |
|---|---:|---|
| RESEARCH_SOURCE_TIMEOUT | 20 | Total seconds per source, including queue/retry/pacing |
| RESEARCH_SYNTHESIS_TIMEOUT | 60 | Total synthesis budget; worker killed on expiry |
| RESEARCH_HTTP_TIMEOUT | 8 | HTTP operation timeout |
| RESEARCH_ATTEMPTS | 3 | Maximum retry attempts |
| RESEARCH_BACKOFF | 0.5 | Exponential delay base; 0.5 then 1.0 seconds |
| RESEARCH_CONCURRENCY | 3 | Maximum simultaneous source operations |
| RESEARCH_RATE_INTERVAL | 1 | Seconds between dispatches to a host |
| RESEARCH_ARXIV_INTERVAL | 3 | arXiv host dispatch interval |
| RESEARCH_CACHE_TTL | 3600 | Cached source lifetime in seconds |
| RESEARCH_CACHE_DIR | .cache/researcher | Atomic JSON cache directory |
| RESEARCH_MAX_QUESTION_LENGTH | 2000 | Raw question character limit |
| RESEARCH_MAX_RESULTS | 3 | Per-source result cap |
| RESEARCH_LOG_LEVEL | INFO | DEBUG, INFO, WARNING, ERROR, CRITICAL |

Retries apply to network/unknown provider failures, HTTP 429 and 5xx. Permanent 4xx responses are not retried. `Retry-After` supports seconds and HTTP dates. Exhausted transport retries are not multiplied by the outer AI retry. The limiter persists across questions in one app instance; it does not coordinate independent processes.

Cache keys combine namespace, source and normalized question. Normalization ignores case, whitespace and a trailing question mark while preserving meaningful punctuation. Offline and live namespaces never mix. TTL expiry/corruption produces a miss; a disk failure does not destroy a successful answer. Expired records are not automatically evicted from disk.

Diagnostics use JSON logging on stderr, separate from stdout results. Events contain lengths/counts, status and duration. Raw payloads and provider exception strings are deliberately omitted to avoid disclosing credentials or private questions.

## Tests and quality

Install the test dependencies with `python -m pip install -r requirements-dev.txt`.

```bash
python -m pytest tests --cov=researcher --cov-report=term-missing --cov-fail-under=60
python -m ruff check researcher tests/test_se*.py
python -m mypy researcher
```

Results refreshed on 17 September 2026, Python 3.12.14 / Windows: **121 passed; 93.85% coverage**. The coverage denominator is the `researcher` application, not the supplied provider SDK wrappers. Tests cover real offline parsers, cache contracts, 429/503 retries, no 401 retry, Wikipedia summary retries, deadlines, concurrency, worker failures, missing citations and CLI behavior. The root fixture blocks external sockets but allows asyncio's loopback wakeup sockets. No API key is needed.

The [CI workflow](.github/workflows/ci.yml) checks linting, types, tests, both demos and offline Docker execution. [Recorded verification](artefacts/final-verification.json) includes tool versions and coverage.

## Docker

```bash
docker build -t vertex-research .
docker run --rm --network none vertex-research
docker run --rm --env-file .env vertex-research ask "What is photosynthesis?"
docker run --rm -v research-cache:/app/.cache --env-file .env vertex-research demo
```

The image runs as a non-root user. Its default command is the complete offline demo. The host build, offline demo, doctor and container UI health checks passed; the saved log is `artefacts/docker-verification.txt`. The image is 338,510,564 bytes. PR #1 reported two successful checks before merge. Direct dependencies are pinned; the dependency set is not a complete transitive lock.
