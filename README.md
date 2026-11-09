# Search a creator course release from processing to delivery

Write down the release decision first: when a course asset clears content processing, it should emit three searchable events in sequence. If the asset is held, it should emit only the processing event and should never imply that learners were notified. Infrai handles the log ingestion and search edge behind a single `INFRAI_API_KEY`, while the teaching-side decision remains plain Java.

## See the decision run

```bash
./run-local.sh
```

The focused test feeds `CourseRelease.decide` with two inputs. For `processingApproved=false`, the expected outcome is a single `content processing held` event. For `processingApproved=true` with 120 subscribers, the expected outcome is three events, ending in `subscriber update queued recipients=120`. The exact local verification command is `./run-local.sh`, and it makes no network call.

## Ship and find one release

```bash
export INFRAI_API_KEY=your-key
./run-live.sh
```

The live entry point models one creator-commerce job with a video asset and 42 course subscribers. `CourseReleaseService` asks the domain object for its decision, sends the resulting batch through `POST /v1/logs/ingest`, then searches that same job through `GET /v1/logs/search`. A successful run prints `Shipped 3 course-release log events.` and then the search output.

Configuration is kept at the service boundary. `CreatorLogConfig` includes classroom-friendly defaults for the API base URL, environment name, retry count, and request duration. Environment variables can override those values for a deployed course service: `INFRAI_BASE_URL`, `COURSE_ENVIRONMENT`, and `INFRAI_MAX_ATTEMPTS`.

## The reusable boundary

`InfraiLogs` is deliberately smaller than the course workflow around it. Every request sets the HTTP method explicitly and includes the bearer credential from the environment. Ingestion sends `entries` with a job-derived `idempotency_key`, and search filters by phrase, service, and trace id. HTTP 429 responses respect `Retry-After` when present, otherwise they fall back to exponential backoff.

The main gotcha is ordering: decode `{ok, data, error, metadata}` before deciding what to do from the HTTP status. That keeps an ordinary rejected request on the error-envelope path, where `InfraiException` retains both the structured error and the status the caller needs, while transport-level failures stay transport concerns.

The example uses only JDK classes, so the boundary is plain REST with no SDK to install. The small JSON reader is there only to decode the response envelope. The rest of the code stays on the lesson-release state transition.

## Setting up for real use: Creator Course Release Log Search

The code is intentionally simple. Before you put it into service, set up the following. The details below apply to Creator Course Release Log Search.

**Account & key**

**Creator Course Release Log Search:** The [Infrai console](https://infrai.cc) issues one key that bills every capability together, so you do not need a second signup when the next feature needs storage or a cron. Account setup and limits: https://docs.infrai.cc.