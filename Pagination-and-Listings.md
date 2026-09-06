Several SocialKit operations return a cursor and a `hasMore` indicator instead of a numbered page. The cursor is opaque: return it to the same operation unchanged, do not parse it, and stop when the API indicates there are no more items. [1] [2]

## The cursor pattern

The following example paginates TikTok comments. The loop stops if `HasMore` is nil or false, if the cursor is absent, or if the context is cancelled. This avoids an accidental infinite loop when a server response is incomplete.

```go
func allTikTokComments(ctx context.Context, client *socialkit.Client, videoURL string) ([]socialkit.TikTokComment, error) {
    var all []socialkit.TikTokComment
    var cursor *string

    for {
        page, _, err := client.TikTok.Comments(ctx, &socialkit.CommentsRequest{
            URL:    videoURL,
            Limit:  socialkit.IntPtr(50),
            Cursor: cursor,
        })
        if err != nil {
            return nil, err
        }

        all = append(all, page.Comments...)
        if page.HasMore == nil || !*page.HasMore || page.Cursor == nil || *page.Cursor == "" {
            return all, nil
        }
        cursor = page.Cursor
    }
}
```

> **Do not construct or mutate a cursor.** It belongs to the upstream API and may change format without notice. Store it only if your workflow intentionally supports resumable processing.

## Cursor-capable result types

| Operation | Request type | Result type | Continuation fields |
|---|---|---|---|
| TikTok comments | `CommentsRequest` | `TikTokComments` | `HasMore`, `Cursor` |
| Instagram comments | `CommentsRequest` | `InstagramComments` | `HasMore`, `Cursor` |
| Facebook comments | `CommentsRequest` | `FacebookComments` | `HasMore`, `Cursor` |
| TikTok channel videos | `ListRequest` | `TikTokChannelVideos` | `HasMore`, `Cursor` |
| TikTok search | `SearchRequest` | `TikTokSearchResult` | `HasMore`, `Cursor` |
| TikTok hashtag search | `HashtagSearchRequest` | `TikTokHashtagResult` | `HasMore`, `Cursor` |
| Instagram channel posts | `ListRequest` | `InstagramChannelPosts` | `HasMore`, `Cursor` |
| Instagram channel reels | `ListRequest` | `InstagramChannelReels` | `HasMore`, `Cursor` |
| X/Twitter tweets | `TweetsRequest` | `TwitterTweets` | `NextCursor` |

The exact cursor availability is inferred from returned model fields and can vary by endpoint and upstream response. In particular, YouTube comments are modelled as a flat `YouTubeComments` result without cursor fields. [2] [3]

## Limit and filter conventions

Specify a pointer only if you need to override an endpoint’s default. The SDK enforces some upper bounds before making the request, which provides earlier feedback than a remote validation error. [4]

| Operation | Request fields | SDK validation |
|---|---|---|
| YouTube comments | `Limit`, `SortBy` | `Limit` must be at most 100. |
| YouTube videos | `Limit`, `FullDetails` | `Limit` must be at most 30. |
| TikTok channel videos | `Limit`, `Cursor` | `Limit` must be at most 100. |
| TikTok search | `Limit`, `Cursor`, `SortBy`, `DatePosted` | `Limit` must be at most 100. |
| TikTok hashtag search | `Limit`, `Cursor` | `Hashtag` is supplied without `#`; `Limit` must be at most 100. |
| Instagram posts/reels | `Limit`, `Cursor` | Cursor pagination may be available. |
| Instagram reels search | `Limit`, `Page` | If `Page` is supplied, it must equal 1. |
| LinkedIn company posts | `Limit` | `Limit` must be at most 50. |

The documented filter values include `top`/`new` for YouTube comment sorting; `relevance`, `date`, `views`, or `rating` for YouTube search sorting; and `relevance`, `likes`, or `date` for TikTok search sorting. Values that are valid upstream may evolve, so verify the endpoint’s current documentation before exposing filters directly to end users. [1]

## Paginators for multiple result types

A generic paginator is less useful here because the Go result models expose different item fields (`Comments`, `Results`, `Items`, or `Tweets`). Prefer a small, endpoint-specific loop. It is easier to read and lets the compiler preserve the concrete item type.

```go
var cursor *string
for {
    result, meta, err := client.Instagram.ChannelReels(ctx, &socialkit.ListRequest{
        URL:    profileURL,
        Limit:  socialkit.IntPtr(25),
        Cursor: cursor,
    })
    if err != nil {
        return err
    }

    for _, reel := range result.Items {
        process(reel)
    }
    observe(meta)

    if result.HasMore == nil || !*result.HasMore || result.Cursor == nil {
        break
    }
    cursor = result.Cursor
}
```

Keep an application-level maximum page count or item count when processing user-provided input. This creates a predictable cost and execution bound even if an upstream service continues to return cursors.

## Resumable workflows

To resume a listing later, persist the original resource URL, the last opaque cursor, and a versioned record of the filters that produced it. Do not assume that results are immutable between runs; platform content can be deleted, reordered, or made private. Deduplicate using a platform item ID where the response model exposes one, such as `TikTokVideoItem.VideoID`, `InstagramPostItem.ID`, or `TwitterTweet.ID`. [3]

| Persist | Do not persist as a credential |
|---|---|
| Resource URL, search query, filters, cursor, observed item IDs, last successful time | Access key, raw authorization headers, or unreviewed full raw response bodies |

## Rate limits and costs

Inspect `ResponseMeta` after each page when a long-running process needs to regulate throughput. `RateLimitRemaining`, `RateLimitReset`, `CreditsUsed`, and `CreditsRemaining` are pointers because the related headers are optional. If an API request returns `429`, the SDK can retry only when you enabled `WithRetry`; otherwise handle the typed error and schedule the next attempt according to `Retry-After` when present. [5] [6]

## References

[1]: https://github.com/tigusigalpa/socialkit-go/blob/main/docs/upstream-compatibility.md "Pagination, filters, and upstream compatibility"
[2]: https://github.com/tigusigalpa/socialkit-go/blob/main/models.go "Pagination result models"
[3]: https://github.com/tigusigalpa/socialkit-go/blob/main/README.md "SDK pagination example and service usage"
[4]: https://github.com/tigusigalpa/socialkit-go/blob/main/youtube.go "YouTube service validation"
[5]: https://github.com/tigusigalpa/socialkit-go/blob/main/meta.go "Response metadata"
[6]: https://github.com/tigusigalpa/socialkit-go/blob/main/request.go "Retry behavior"
