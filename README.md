<h1 align="center">
  <a href="https://www.olostep.com/"><img src="docs/assets/banner.jpg" alt="Olostep SDK for Blood — olostep.com" width="100%"></a>
</h1>

<p align="center">
  <strong>Scrape, crawl, search and answer from Blood.</strong><br>
  Typed effects. Linear API keys. Clean Markdown from any page.
</p>

<p align="center">
  <a href="LICENSE"><img src="docs/assets/license.svg" alt="License: MIT"></a>
  <a href="https://github.com/anomalyco/blood"><img src="docs/assets/compiler.svg" alt="Compiler: blood 0.0.26"></a>
  <img src="docs/assets/status.svg" alt="Status: experimental">
</p>

<p align="center">
  <a href="https://www.olostep.com/"><img src="docs/assets/visit.svg" alt="Visit olostep.com"></a>
  <a href="https://docs.olostep.com"><img src="docs/assets/docs.svg" alt="Read the docs"></a>
</p>

<p align="center">
  <a href="#install">Install</a> ·
  <a href="#quickstart">Quickstart</a> ·
  <a href="#handle-errors">Errors</a> ·
  <a href="#test-your-code">Tests</a> ·
  <a href="#links">Docs</a>
</p>

> [!WARNING]
> **This SDK is experimental. Do not use it in production.** Blood and its `http` package still
> change between releases, and the TLS code in `http` is early pre-alpha and unaudited.

`olostep` calls the [Olostep API](https://docs.olostep.com) from Blood. It covers scrapes, batches,
crawls, maps, answers, searches and retrieve. It supports exactly one compiler: `blood` 0.0.26.

The SDK opens no connection itself. Its functions declare `needs { http.Client }`, and your program
provides the transport.

## Install

Version 0.1.0 is not released yet. After the release, add the package by its Git tag. List `http`
as well, because your program names its layers.

```blood
Package {
    name: "app"
    toolchain: "0.0.26"
    entry: "app.main"
    deps: [
        Dep {
            name: "olostep"
            source: .Git { url: "https://github.com/olostep-api/olostep-blood.git", tag: "v0.1.0" }
            caps: [.Clock, .Fs, .Net, .Process, .Random, .Scheduler]
        }
        Dep { name: "http", source: .Blood, caps: [.Clock, .Fs, .Net, .Process, .Random, .Scheduler] }
    ]
    grants: [
        Grant { via: ["olostep", "http", "schedule"], caps: [.Clock] }
        Grant { via: ["olostep", "http", "tls"], caps: [.Fs] }
        Grant { via: ["olostep", "http", "tls.io"], caps: [.Fs, .Net] }
    ]
}
```

Keep the three grants as they are. With `http` as a direct dependency, `blood` refuses a fourth grant
for `["olostep", "http"]`.

Then run `blood pkg lock`.

## Quickstart

Get an API key from [Olostep.com/dashboard](https://www.olostep.com/dashboard). Set `OLOSTEP_API_KEY`, and run this program with `blood run`:

```blood
namespace app

fn scrape_markdown(client: olostep.Client, url: str) -> str
    needs { http.Client }
    fails { olostep.ApiError, olostep.DecodeError, olostep.TransportError, olostep.ValidationError, olostep.TimeoutError }
{
    let scrape: olostep.Scrape = client.create_scrape(olostep.ScrapeRequest {
        url_to_scrape: url.clone()
        formats: ["markdown"]
    })?
    let content: Option<view std.json.Value> = scrape.result.get_view("markdown_content")
    if content is .Some(value) { value.as_str() ?? "" } else { "" }
}

fn report(api_key: str, url: str) -> str needs { http.Client } {
    try {
        let client: olostep.Client = olostep.Client.new(api_key)?
        defer client.close()
        scrape_markdown(client, url)?
    } catch {
        olostep.ApiError { status, code, request_id, .. } => "The API refused the request: HTTP $status, code $code, request $request_id"
        olostep.DecodeError { detail, .. } => "The API sent an unexpected response: $detail"
        olostep.TransportError { detail, retryable } => "The request failed: $detail (safe to resend: $retryable)"
        olostep.ValidationError { field, detail } => "The value of $field $detail"
        olostep.TimeoutError { phase } => "The request timed out: $phase"
    }
}

pub fn main() fails { std.sys.IoError } {
    provide { std.sys.Host, http.DnsLookup, http.ClientFetch(http.ClientFetchConfig.default()) } {
        let api_key: str = std.sys.Env.var("OLOSTEP_API_KEY") ?? ""
        std.sys.Stdio.write_out("${report(api_key, "https://example.com")}\n")?
    }
}
```

[`examples/quickstart`](examples/quickstart) holds the same program with offline tests.

### Close the client

`olostep.Client` owns the API key and is a linear value: the compiler refuses a path that drops it.
Write `defer client.close()` right after you create it. `close` wipes the key from the client.

`Client.new` calls `https://api.olostep.com`. `Client.with_base_url` calls another origin.

## Read a response

Each response has typed fields for what the API always sends. `raw` holds the whole JSON object, so
you can also read fields that this version does not know. The `result` of an answer or a search is
`null` when the API sends none.

## Handle errors

| Error | What happened |
| --- | --- |
| `ApiError` | The API answered with a status outside 200 to 299. It carries `status`, `code`, `error_type`, `title`, `detail`, `request_id`, `retry_after`, `errors` and `raw`. |
| `DecodeError` | A 2xx response was not the JSON that the SDK expects. |
| `TransportError` | The exchange ended without a complete response, or the body was larger than 32 MiB. `retryable` is true only when the SDK knows that no request was sent. |
| `ValidationError` | The SDK refused a value before it sent a request. |
| `TimeoutError` | A phase of the request took too long. `phase` names it. |
| `PaginationError` | A page walk met a cursor that it cannot use, or used up its page budget. |
| `WaitTimeoutError` | A wait used up its time budget. The job keeps running. |
| `JobStateError` | A batch or a crawl reached a status other than `in_progress` or `completed`. |

When you print an error, the SDK puts no API key, request header or response body into the text.
Only short, single-line ASCII identifier labels for `code`, `type`, `FieldError.field`, and job
statuses are printed; values with spaces, newlines or free-form text are omitted. `raw`, `detail`,
`title` and `message` of an `ApiError` hold more text from the API. Check any text from the API
before you log it.

## Set a timeout

A call may take 90 seconds in total. Pass `timeout` to change that for one call:

```blood
fn read_scrape(client: olostep.Client, id: str) -> olostep.Scrape
    needs { http.Client }
    fails { olostep.ApiError, olostep.DecodeError, olostep.TransportError, olostep.ValidationError, olostep.TimeoutError }
{
    client.get_scrape(id, olostep.CallOptions { timeout: .Some(http.ClientTimeout { total_ms: 20_000 }) })?
}
```

## Avoid duplicate work

The SDK sends each request once. It never retries and never creates an idempotency key. To resend a
request safely, pass your own key and use the same key again. Create and metadata update calls accept
one; the other typed calls refuse it.

```blood
fn create_batch_once(client: olostep.Client, key: str) -> olostep.Batch
    needs { http.Client }
    fails { olostep.ApiError, olostep.DecodeError, olostep.TransportError, olostep.ValidationError, olostep.TimeoutError }
{
    let body: olostep.BatchRequest = olostep.BatchRequest {
        items: [olostep.BatchItem { url: "https://example.com", custom_id: .Some(.Str("item-1")) }]
    }
    client.create_batch(body, olostep.CallOptions { idempotency_key: .Some(key.clone()) })?
}
```

`idempotent_replayed` tells you whether the API replayed an earlier response.

## Use metadata

Metadata values are text, numbers or flags. An update merges: it keeps the keys that you do not send.
To remove a key, call `clear_key` or set `.Null`. `MetadataPatch.Clear` removes all of them.

```blood
fn tag_scrape(client: olostep.Client, id: str) -> olostep.Scrape
    needs { http.Client }
    fails { olostep.ApiError, olostep.DecodeError, olostep.TransportError, olostep.ValidationError, olostep.TimeoutError }
{
    let changes: olostep.Metadata = olostep.Metadata.new()
    changes.set("team", .Text("growth"))
    changes.set("reviewed", .Flag(true))
    changes.clear_key("draft")
    client.update_scrape_metadata(id, .Merge(changes))?
}
```

To send metadata with a create call, set `metadata: .Some(m.to_json())`. Create calls accept a
metadata object (omit the field to leave metadata unset). The item of a batch accepts text values
only.

## Wait for a job, then read its pages

`wait_for_batch` and `wait_for_crawl` poll until the job completes. They stop after 10 minutes unless
you pass other `WaitOptions`. One final status read runs at the deadline, and a request already
running is not interrupted.

`next_batch_items_page` and `next_crawl_pages_page` read one page at a time. A walk stops after 100
pages with `PaginationError`; its `next_cursor` string carries the cursor you can parse to `i64`
and pass to `PageWalk.starting_at`.

```blood
fn count_items(client: olostep.Client, batch_id: str) -> u64
    needs { http.Client, std.sys.Clock }
    fails {
        olostep.ApiError, olostep.DecodeError, olostep.TransportError, olostep.ValidationError, olostep.TimeoutError
        olostep.WaitTimeoutError, olostep.JobStateError, olostep.PaginationError
    }
{
    let _ = client.wait_for_batch(batch_id, olostep.WaitOptions { max_wait_ms: 60_000, poll_interval_ms: 2_000 })?
    let count: u64 = 0
    let walk: olostep.PageWalk = olostep.PageWalk.new()
    while client.next_batch_items_page(batch_id, olostep.BatchItemsParams {}, mut walk)? is .Some(page) {
        count += page.items.len()
    }
    count
}
```

`collect_batch_items` and `collect_crawl_pages` return all entries at once.

## Call other endpoints

`raw_request` sends a request to any path of the API with the same key, limits and errors:

```blood
fn list_monitors(client: olostep.Client) -> std.json.Value
    needs { http.Client }
    fails { olostep.ApiError, olostep.DecodeError, olostep.TransportError, olostep.ValidationError, olostep.TimeoutError }
{
    client.raw_request(olostep.RawRequest { method: .Get, path: "/v1/monitors", query: [("include_deleted", "true")] })?.raw
}
```

## Choose a transport

**For development, use `http.ClientFetch`**, as in the quickstart. It opens a new connection for each
request, follows no redirect, and connects over IPv4 only. Its TLS is the unaudited Blood code.

**On Linux, `http.Client.ReactorWithTls` accepts a TLS layer of your choice.** It reuses connections
and takes its TLS from an `http.ClientTls` layer. Blood ships `tls.openssl.Live`, a TLS 1.3 client
over the system's OpenSSL 3.0 or later. That layer implements `tls.Tls`, not `http.ClientTls`, so you
must write the `http.ClientTls` layer that connects the two. This SDK ships no such layer, and **no
test covers the SDK over OpenSSL**. The OpenSSL package runs native code, so its dependency needs
`allow_ffi: true` and `caps: [.Fs, .Random]`. It does not rotate encryption keys on long connections
by itself. Read `pkg/tls/openssl/README.md` in the Blood repository at tag `v0.0.26` first.

If you stack `http.Client.Retry` over your transport, it resends `GET` requests. With its default
settings it does not resend a `POST`.

## Test your code

Provide `http.Client.Stub` instead of a real transport. This test sends nothing:

```blood
test "the report holds the Markdown of the page" {
    provide { http.Client.Stub(http.ClientStubConfig.empty()) } {
        http.ClientStubCtrl.on_post("/v1/scrapes", 200, r##"{"id":"s1","object":"scrape","created":1,"url":"https://example.com","retrieve_id":"r1","result":{"markdown_content":"# Example"},"metadata":{}}"##)
        assert report("test-key", "https://example.com") == "# Example"
    }
}
```

## Work on this repository

The repository is a workspace with two members: the SDK and `examples/quickstart`. `workspace.blood`
pins the compiler and holds the grants. Run these commands from the root:

```sh
blood pkg lock
blood check
blood lint --json
blood test
```

To build the example, run `blood build` inside `examples/quickstart`, or `blood build quickstart.main`
from the root.

## License

[MIT](LICENSE)

## Links

- [Website](https://www.olostep.com)
- Docs
  - [SDK docs](https://docs.olostep.com/sdks/overview)
  - [API reference](https://docs.olostep.com/get-started/welcome)
