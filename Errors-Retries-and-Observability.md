The SDK maps failed requests into errors that can be examined idiomatically with `errors.Is` and `errors.As`. This lets an application distinguish invalid input, authentication failures, credit shortages, unavailable content, rate limiting, server failures, transport problems, and a failed asynchronous download job without parsing text. [1]

## Error taxonomy

| Sentinel error | Typical source | Detail available with `errors.As` |
|---|---|---|
| `ErrBadRequest` | HTTP 400 | `*APIError` |
| `ErrUnauthorized` | HTTP 401 | `*APIError` |
| `ErrForbidden` | HTTP 403 that is not an insufficient-credit response | `*APIError` |
| `ErrInsufficientCredits` | HTTP 403 with code `insufficient_credits` | `*APIError`, `*InsufficientCreditsError` |
| `ErrNotFound` | HTTP 404 | `*APIError` |
| `ErrRateLimited` | HTTP 429 after available retries are exhausted | `*APIError` |
| `ErrServer` | HTTP 500 or 503 | `*APIError` |
| `ErrTransport` | Network or other transport-layer failure | No API response is guaranteed. |
| `ErrTimeout` | Defined SDK sentinel | Use context errors and/or the underlying client timeout to identify local timeouts. |
| `ErrDecode` | Response decoding failure | May include metadata when an HTTP response was received. |
| `ErrAsyncJobFailed` | A v2 download job entered `failed` while using `Downloads.Wait` | `*AsyncJobFailedError` |

SocialKit documents `400`, `401`, `403`, `404`, `429`, `500`, and `503` responses. The SDK maps its documented `403` `insufficient_credits` code to the specialised credit error. [1] [2]

## Classify errors correctly

```go
result, meta, err := client.YouTube.Transcript(ctx, &socialkit.FetchRequest{URL: videoURL})
if err != nil {
    switch {
    case errors.Is(err, socialkit.ErrBadRequest):
        return fmt.Errorf("validate the supplied URL: %w", err)

    case errors.Is(err, socialkit.ErrUnauthorized), errors.Is(err, socialkit.ErrForbidden):
        return fmt.Errorf("check SocialKit access-key configuration: %w", err)

    case errors.Is(err, socialkit.ErrInsufficientCredits):
        var creditErr *socialkit.InsufficientCreditsError
        if errors.As(err, &creditErr) {
            return fmt.Errorf("need %.0f more credits: %w", creditErr.ShortfallCredits, err)
        }
        return err

    case errors.Is(err, socialkit.ErrRateLimited), errors.Is(err, socialkit.ErrServer):
        // Queue or schedule a later retry according to your application policy.
        return err

    case errors.Is(err, socialkit.ErrNotFound):
        // Treat unavailable or unsupported content as a normal business outcome.
        return nil

    default:
        return err
    }
}

_ = result
_ = meta
```

Use `errors.Is` for control flow. Use `errors.As` only when you need fields from the concrete error object.

## Inspect `APIError`

Every non-2xx HTTP failure becomes an `*APIError` internally, including errors that also match a sentinel. Its fields contain the HTTP status, upstream message, machine-readable code when present, a redacted raw body, and optional response metadata. [1]

```go
var apiErr *socialkit.APIError
if errors.As(err, &apiErr) {
    log.Printf(
        "socialkit request failed: status=%d code=%q message=%q",
        apiErr.StatusCode,
        apiErr.Code,
        apiErr.Message,
    )
    if apiErr.Meta != nil && apiErr.Meta.RetryAfter != nil {
        log.Printf("retry after: %d seconds", *apiErr.Meta.RetryAfter)
    }
}
```

Do not use `RawBody` as a stable machine contract. It is a debugging aid, limited to 1 MiB for non-success responses and redacted before the SDK exposes it. Prefer `StatusCode`, `Code`, and typed fields. [3]

## Handle an insufficient credit balance

`InsufficientCreditsError` exposes fields for required, remaining, and shortfall credits; reset time; upgrade and top-up URLs; and an incident ID. Treat those fields as optional integration detail: log or act on them only when the value is populated, and retain the accompanying `APIError` for the upstream status and code. [1] [2]

```go
var creditErr *socialkit.InsufficientCreditsError
if errors.Is(err, socialkit.ErrInsufficientCredits) && errors.As(err, &creditErr) {
    log.Printf(
        "credit shortfall: required=%.0f remaining=%.0f shortfall=%.0f",
        creditErr.RequiredCredits,
        creditErr.RemainingCredits,
        creditErr.ShortfallCredits,
    )
    if creditErr.ResetAt != nil {
        log.Printf("estimated reset: %s", creditErr.ResetAt.Format(time.RFC3339))
    }
}
```

Do not send your user automatically to an `UpgradeURL` or `TopUpURL` without an intentional product decision. Treat URLs returned by an API as external data and validate how they are presented in your application.

## Retry behavior

Retries are **disabled by default**. When `WithRetry` sets more than one total attempt, the SDK retries transport errors and HTTP `429`, `500`, `502`, `503`, and `504` responses. It does not retry `400`, `401`, `403`, or `404`. A valid upstream `Retry-After` value takes precedence; otherwise, the retry delay grows exponentially from the configured base delay and includes up to 25% jitter. [3] [4]

```go
client := socialkit.NewClient(
    key,
    socialkit.WithRetry(3, time.Second),
)
```

| Situation | Recommended application response |
|---|---|
| `400` | Correct the request before re-submitting. |
| `401` / `403` | Verify key configuration or access/credit state; do not retry automatically. |
| `404` | Treat as unavailable or unsupported source content unless the source is expected to appear later. |
| `429` | Honour `Retry-After` when present; reduce concurrency or schedule a retry. |
| `5xx` or transport error | Retry only within an explicit, bounded resilience policy. |
| POST request | Remember that SDK retry opt-in also permits POST retries, which may repeat a billable request. |

## Context cancellation and timeouts

The provided context is checked before each retry attempt and during the backoff wait. If the context ends, the SDK returns `ctx.Err()`. Use an explicit deadline per work item so an application can shut down cleanly or abandon stale requests. [3]

```go
ctx, cancel := context.WithTimeout(context.Background(), 20*time.Second)
defer cancel()

_, _, err := client.Instagram.Stats(ctx, &socialkit.FetchRequest{URL: postURL})
if errors.Is(err, context.DeadlineExceeded) {
    // Record and decide whether the job may be retried later.
}
```

## Observe metadata safely

`ResponseMeta` makes it possible to record response-level signals without tying every domain model to HTTP details. Capture safe, low-cardinality values such as status codes and credit/rate-limit counters. The SDK excludes authentication-related headers and redacts credential-like values from `RawBody`. [3] [5]

```go
func recordMeta(meta *socialkit.ResponseMeta) {
    if meta == nil {
        return
    }

    log.Printf("socialkit status=%d", meta.HTTPStatus)
    if meta.CreditsRemaining != nil {
        log.Printf("socialkit credits_remaining=%.0f", *meta.CreditsRemaining)
    }
    if meta.RateLimitRemaining != nil {
        log.Printf("socialkit rate_limit_remaining=%d", *meta.RateLimitRemaining)
    }
}
```

Protect your users’ data as well as credentials. Avoid storing source URLs, transcript text, raw third-party payloads, and temporary download URLs unless your privacy model and retention policy permit it.

## Async job failures

When `Downloads.Wait` observes a job in the `failed` state, it returns `AsyncJobFailedError`. This error implements matching for `ErrAsyncJobFailed` and carries `Message`, `ErrorCode`, and `Retryable`. [1] [6]

```go
job, _, err := client.Downloads.Wait(ctx, jobID, nil)
if errors.Is(err, socialkit.ErrAsyncJobFailed) {
    var failed *socialkit.AsyncJobFailedError
    if errors.As(err, &failed) && failed.Retryable {
        // Decide whether to start a new job under your application policy.
    }
    return err
}
_ = job
```

## References

[1]: https://github.com/tigusigalpa/socialkit-go/blob/main/errors.go "socialkit-go typed errors"
[2]: https://docs.socialkit.dev/api-reference/errors "SocialKit Error Reference"
[3]: https://github.com/tigusigalpa/socialkit-go/blob/main/request.go "Request processing, retry, and redaction"
[4]: https://github.com/tigusigalpa/socialkit-go/blob/main/options.go "WithRetry configuration"
[5]: https://github.com/tigusigalpa/socialkit-go/blob/main/meta.go "ResponseMeta"
[6]: https://github.com/tigusigalpa/socialkit-go/blob/main/downloads.go "Async download waiting"
