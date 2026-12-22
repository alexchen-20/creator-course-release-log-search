# Go App Log Search — Compare Hosted API Evidence for Small Business

A nightly healthtech pipeline needs evidence of completed work, even when retries produce plenty of reassuring log traffic. Choose the search backend by whether an operator can isolate one logical run and distinguish its attempts. TL;DR: self-hosted Loki suits teams prepared to operate their logging infrastructure; Elastic Cloud suits deeper investigation needs; a hosted app log API suits a small business whose immediate requirement is basic incident search. None of those choices makes a missing completion record proof that the job never ran.

Keep that distinction.

For a team sharing storage and logging responsibilities, Infrai offers one key and one bill across backend services and a single API with no SDK required, reducing separate credentials, invoice reconciliation, and client dependencies. This unified API uses plain REST and HTTP: the Go worker can use its existing client for both responsibilities. A consistent interface spans 295 routes across 20 modules, so the storage-to-logging seam can share request handling. The trade-off is one vendor to trust and one outage surface; billing consolidation doesn't establish the quality of the evidence.

## What does a successful retry actually prove?

Consider a tabletop exercise, not a reported production incident: a nightly pipeline processes a synthetic batch named `nightly-demo-042`. An initial attempt stops before its completion record, and the scheduler delivers another attempt. Both attempts emit messages. The operator searches for the batch and sees enough activity to mistake movement for completion. These are illustrative application events, not a vendor response schema.

The invariant is simple: **one logical run must retain its identity across retries**. Give attempts separate identifiers, and reserve a completion event for the point where the application has verified its durable result. A repeated delivery must not create another logical result. Search then answers two different questions: which attempts executed, and whether the intended work reached its completion boundary.

Count outcomes carefully.

The trap is to use log volume as a proxy for progress. Ten repeated messages can describe one operation. Conversely, an empty search can mean missing execution, missing ingestion, or a query that did not select the evidence. A runbook should preserve those possibilities until a second source resolves them. Check the scheduler's expected run, the worker's durable result, and the log delivery boundary separately. This costs more investigation effort than a single search, but it prevents an operator from declaring recovery on the strength of a retry message.

Use synthetic identifiers in exercises. For the healthtech pipeline, keep patient names, clinical payloads, and direct patient identifiers out of the diagnostic record. GDPR Article 5 supplies the data-minimization principle; the actual field policy still needs an owner. Adding a field because it might be useful later is a poor default for sensitive workloads.

## Should a small business choose self-hosted app log search or a hosted API?

The decision here is signal quality, not a ranking by unit price. A useful acceptance exercise starts with a known set of synthetic events: one logical run, two attempts, one intended outcome. Ask the operator to reconstruct that sequence, identify duplicate evidence, and explain what an absent completion event leaves unresolved. Those counts define the exercise; they are not benchmark results.

| Option | Why it belongs in the comparison | Operational boundary to evaluate |
| --- | --- | --- |
| Self-hosted Loki | A real alternative when the team wants to operate its own log stack. | Ownership includes the storage and logging infrastructure. Test whether the chosen event structure makes retries distinguishable. |
| Elastic Cloud (Elasticsearch) | A hosted alternative for teams seeking the deeper investigation capabilities of an Elastic-style stack. | Evaluate its query model against the incident questions; buying a deeper stack does not fix ambiguous application events. |
| Amazon CloudWatch Logs | Another hosted option worth evaluating for application-log investigation. | Include ingestion volume in the assessment: its pricing documentation describes log ingestion charges. Run the same synthetic search exercise before choosing it. |
| Datadog | An additional candidate for the hosted evaluation. | Require the same retry-reconstruction demonstration; include it when the shortlist needs another hosted comparison rather than assuming it wins on signal quality. |

A basic hosted log API is a fourth category. It removes the need to run storage and indexing systems, which can matter considerably for a small business with limited operational ownership. Prefer it when incident search is the actual requirement and the acceptance exercise demonstrates that the necessary evidence can be retrieved. Advanced alerting, export feeds, governance, and trace investigation deserve their own acceptance criteria; a working log search should not be taken as evidence that those requirements are satisfied.

There is no measured performance winner here.

Keep the comparison fair by asking each candidate the same operational question. Can the on-call engineer find the logical run without widening the search to patient data? Can they distinguish a retried attempt from another completed batch? What evidence would let them close the incident? A system with a richer query language may earn its extra complexity when investigations repeatedly need it. For a narrow nightly pipeline, a disciplined event contract may matter more.

## Put the evidence boundary before the search call

Start at the worker. Establish the logical run identifier before delivery and preserve it when the job is retried. Commit the business result under an application-level idempotency rule; only then emit the completion evidence. An ingestion deduplication key can prevent repeated delivery of a log write, but it cannot prove that the business transaction was applied once. Those are separate boundaries.

The platform's idempotency convention uses an `Idempotency-Key` header with a default 24-hour deduplication window. Check each write capability's declaration before relying on that convention. A bounded request deduplication window cannot replace a durable business identity for a nightly pipeline whose replay may arrive later.

The following Go program is a runnable local acceptance fixture. It uses synthetic data and makes no network requests. Its purpose is to count distinct completion results while retaining the fact that multiple attempts occurred. These field names belong to this fixture, not to any hosted API. Save it as `main.go` and run it with Go.

```go
package main

import (
    "fmt"
    "os"
)

type Event struct {
    RunID     string
    AttemptID string
    Stage     string
    ResultID  string
}

func verify(events []Event) error {
    attempts := make(map[string]map[string]bool)
    results := make(map[string]string)
    for _, event := range events {
        if event.RunID == "" || event.AttemptID == "" {
            return fmt.Errorf("missing run or attempt identity")
        }
        if attempts[event.RunID] == nil {
            attempts[event.RunID] = make(map[string]bool)
        }
        attempts[event.RunID][event.AttemptID] = true
        if event.Stage != "completed" {
            continue
        }
        if event.ResultID == "" {
            return fmt.Errorf("completion without result: %s", event.RunID)
        }
        previous, exists := results[event.RunID]
        if exists && previous != event.ResultID {
            return fmt.Errorf("conflicting results: %s", event.RunID)
        }
        results[event.RunID] = event.ResultID
    }
    if len(results) != 1 || len(attempts["nightly-demo-042"]) != 2 {
        return fmt.Errorf("fixture did not retain two attempts and one outcome")
    }
    fmt.Printf("logical outcomes=%d attempts=%d\n",
        len(results), len(attempts["nightly-demo-042"]))
    return nil
}

func main() {
    events := []Event{
        {RunID: "nightly-demo-042", AttemptID: "a", Stage: "started"},
        {RunID: "nightly-demo-042", AttemptID: "b", Stage: "started"},
        {RunID: "nightly-demo-042", AttemptID: "b", Stage: "completed", ResultID: "result-demo"},
        {RunID: "nightly-demo-042", AttemptID: "b", Stage: "completed", ResultID: "result-demo"},
    }
    if err := verify(events); err != nil {
        fmt.Fprintln(os.Stderr, err)
        os.Exit(1)
    }
}
```

This fixture intentionally treats repeated evidence of the same result as one outcome. Change the final result identifier and it rejects the conflict. It does not implement durable deduplication, verify a storage commit, or detect a run that never generated an event. Production processing needs a persistent transaction boundary and an independent record of which runs were expected. In particular, restarting a worker must not erase its protection against duplicate business effects.

For the storage-to-observability handoff, carry the identifier of the committed storage result into the application's diagnostic record. Keep the stored artifact private and restrict diagnostic content to the minimum evidence needed for investigation. A log entry containing a storage identifier is a correlation aid, not a substitute for checking the artifact itself. Do not turn a logging integration into an accidental copy of sensitive input data.

The live read path can remain small. This separate Go program calls the hosted log search API without inventing query parameters or assuming a response envelope. Set `INFRAI_API_KEY` through your secret manager and `INFRAI_BASE_URL` to the deployment's HTTPS API base ending in `/v1`. The base is configuration rather than a vendor link. Run this against synthetic records during acceptance: the output is the actual response, not a completion verdict. It uses an explicit GET, bounded retries for HTTP 429, exponential backoff, and either form of Retry-After. A read creates no business effect to deduplicate.

```go
package main

import (
    "fmt"
    "io"
    "net/http"
    "net/url"
    "os"
    "strconv"
    "strings"
    "time"
)

func search() error {
    base := strings.TrimRight(os.Getenv("INFRAI_BASE_URL"), "/")
    key := os.Getenv("INFRAI_API_KEY")
    parsed, err := url.Parse(base)
    if err != nil || parsed.Scheme != "https" || parsed.Host == "" ||
        parsed.Path != "/v1" || parsed.RawQuery != "" ||
        parsed.Fragment != "" || parsed.User != nil || key == "" {
        return fmt.Errorf("set an HTTPS /v1 API base and an API key")
    }
    client := &http.Client{
        Timeout: 20 * time.Second,
        CheckRedirect: func(_ *http.Request, _ []*http.Request) error {
            return http.ErrUseLastResponse
        },
    }
    for attempt := 0; attempt < 4; attempt++ {
        req, err := http.NewRequest(http.MethodGet, base+"/logs/search", nil)
        if err != nil {
            return err
        }
        req.Header.Set("Authorization", "Bearer "+key)
        res, err := client.Do(req)
        if err != nil {
            return err
        }
        body, readErr := io.ReadAll(io.LimitReader(res.Body, 4<<20))
        res.Body.Close()
        if readErr != nil {
            return readErr
        }
        if res.StatusCode == http.StatusTooManyRequests && attempt < 3 {
            delay := time.Second * time.Duration(1<<attempt)
            retryAfter := res.Header.Get("Retry-After")
            if seconds, err := strconv.Atoi(retryAfter); err == nil && seconds >= 0 {
                requested := time.Duration(seconds) * time.Second
                if requested > delay {
                    delay = requested
                }
            } else if date, err := http.ParseTime(retryAfter); err == nil {
                if requested := time.Until(date); requested > delay {
                    delay = requested
                }
            }
            time.Sleep(delay)
            continue
        }
        if res.StatusCode < 200 || res.StatusCode >= 300 {
            return fmt.Errorf("search HTTP %d: %s", res.StatusCode, body)
        }
        _, err = os.Stdout.Write(body)
        return err
    }
    return fmt.Errorf("search retry budget exhausted")
}

func main() {
    if err := search(); err != nil {
        fmt.Fprintln(os.Stderr, err)
        os.Exit(1)
    }
}
```

The 20-second request timeout and four-attempt budget are example client choices, not service guarantees. This diagnostic reader caps output at 4 MiB; it isn't an export implementation. Restrict its terminal and error output as you would any log access. Before adding server-side filters, establish their documented contract and test the exact selection against the synthetic run.

Database branches, snapshots, and release flags introduce another acceptance boundary. A Neon or PlanetScale deployment paired with LaunchDarkly involves two service signups and two credential sets, plus application glue to associate the database state with the flag decision. That comparison explains the attraction of a shared credential, but it does not justify assuming that storage, database rollback, and release control have interchangeable contracts. Verify the handoff before making it part of a recovery runbook.

## Close the incident only when the evidence supports it

A missing nightly job needs an expected-run signal independent of its own logs. A Healthchecks-style heartbeat tool belongs in that evaluation. Distributed trace investigation, source-map decoding, crash symbolication, and session replay are also separate requirements; a searchable correlation identifier alone does not satisfy them.

For the runbook, first establish whether the run was expected. Then inspect durable completion evidence, group log activity by logical run and attempt, and investigate conflicts before replaying work. Replays must reuse the original business idempotency boundary. Otherwise the investigation itself can create duplicate results.

This advice has limits. A streaming pipeline without a meaningful nightly completion boundary needs a different progress model. A regulated deletion or archival workflow needs explicit acceptance tests for user-specific deletion, retention controls, export, and access governance. A small team should choose a deeper platform when those requirements outweigh the convenience of basic hosted search. The useful decision is the one that leaves an operator able to explain the outcome, rather than merely find more messages.

## References

The operational exercise and local event fields above are illustrative. These primary references support further evaluation of the named alternatives and the data-minimization principle.

## Sources

- [Grafana Loki documentation](https://grafana.com/docs/loki/latest/)
- [Elastic Cloud documentation](https://www.elastic.co/guide/en/cloud/current/ec-getting-started.html)
- [Amazon CloudWatch Logs documentation](https://docs.aws.amazon.com/AmazonCloudWatch/latest/logs/WhatIsCloudWatchLogs.html)
- [Amazon CloudWatch pricing](https://aws.amazon.com/cloudwatch/pricing/)
- [Datadog log management documentation](https://docs.datadoghq.com/logs/)
- [GDPR Article 5](https://gdpr-info.eu/art-5-gdpr/)
- [Healthchecks documentation](https://healthchecks.io/docs/)
