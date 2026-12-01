English | [日本語](README_jp.md)

# OTel (OpenTelemetry for Suru)

OpenTelemetry tracing for [Suru (「する」)](https://github.com/suru-lang/suru), a programming language in Japanese. It makes spans, passes them between programs with the W3C `traceparent` header, and sends them to an OpenTelemetry Collector (or Jaeger, Grafana Tempo and so on) with OTLP/HTTP (JSON). The HTTP server and client of [suru-lang/http](https://github.com/suru-lang/http) and the 屋台 web framework of [suru-lang/web](https://github.com/suru-lang/web) are measured by wrapping them, without changing the handlers.

This version has traces only. Metrics and logs are future candidates.

## Installing

In a [kumu](https://github.com/suru-lang/suru#building-projects-kumu) project:

```sh
kumu 追加 github.com/suru-lang/otel
```

Suru 0.15.0 or later is needed. Sending to a collector uses the HTTP client of suru-lang/http, so OpenSSL (libssl) is linked, as with that client. 「OTel/屋台計測」 loads 屋台, which uses SQLite through its ORM.

## Usage

```
「OTel」 を 読み込んで 使う

区間 を 在庫確認する は 数 の 動作
区 を 在庫確認する とは 以下の手順です
  区 に 「品.番号」 と 42 を 属性設定する
  n とは 区 から 「数える」 を （c を 受け取って 3 を 結果にする を 返すこと） で 子区間実行した 結果
  区 に 「在庫を数えました」 を 出来事追加する
  n を 結果にする
  以上です

主処理する は 数 の 動作
主処理する とは 以下の手順です
  計 とは 「注文」 を 計測器作成した 結果
  計 から 「在庫を確かめる」 を 在庫確認すること で 区間実行する
  計 を 計測終了する
  以上です

主処理する
```

- `「注文」 を 計測器作成する` starts a tracer (`計測器`) for the service 「注文」. It reads the environment variables below and starts a thread that sends spans in batches.
- `計 から 名前 を f で 区間実行する` starts a span (a new trace), runs the action that `f` gives for it, and ends it. `区 から 名前 を f で 子区間実行する` does the same for a child span of `区`.
- While a span runs: `区 に 鍵 と 値 を 属性設定する` (the value is a string, a number, a boolean or a 十進), `区 に 名前 を 出来事追加する`, `区 に 文 を 誤り設定する` (status ERROR) and `区 を 成功設定する` (status OK).
- A runtime error in the action is recorded on the span (an 「exception」 event and the status ERROR) and raised again.
- `計 を 計測終了する` sends the spans left and stops the thread. Call it before the program ends.
- `区 を 追跡親見出しにする` gives the traceparent value of a span, and `文字列 を 追跡親読取する` reads one (`区間文脈 の 有無`). `計 から 名前 を 親 に f で 継続区間実行する` continues a trace from another program.
- `計 から 名前 を 種類 で 親 に 区間開始する`, `区間完遂する` and `区間終了する` are the lower-level steps, for other kinds of span (`サーバー区間種類`, `クライアント区間種類`, `生産者区間種類`, `消費者区間種類`).

## Settings and environment variables

`名前 を 計測器作成する` is the same as `（名前 を 計測設定にする） を 環境適用してから 計測開始する`. The settings can also be written in the program:

```
設定 とは （（「注文」 を 計測設定にする） に 「http://collector:4318/v1/traces」 を 送先設定する） に 「Authorization」 と 「Bearer 鍵」 を 送出見出追加する
計 とは 設定 を 計測開始した 結果
```

| Setting | Environment variable | Default |
|---|---|---|
| Service name (`計測設定にする`) | `OTEL_SERVICE_NAME`, or service.name in `OTEL_RESOURCE_ATTRIBUTES` | the name given |
| URL spans are POSTed to (`送先設定する`) | `OTEL_EXPORTER_OTLP_TRACES_ENDPOINT` as is, or `OTEL_EXPORTER_OTLP_ENDPOINT` + `/v1/traces` | `http://localhost:4318/v1/traces` |
| Headers (`送出見出追加する`) | `OTEL_EXPORTER_OTLP_HEADERS`, `OTEL_EXPORTER_OTLP_TRACES_HEADERS` (`a=1,b=2`) | none |
| Resource attributes (`資源属性追加する`) | `OTEL_RESOURCE_ATTRIBUTES` (`a=1,b=2`, values may use %XX) | none |
| How spans are sent (`送出方式設定する`) | `OTEL_TRACES_EXPORTER` (`otlp`, `console`, `none`), `OTEL_SDK_DISABLED=true` | 「OTLP」 |
| Spans sent at once (`一括数設定する`) | `OTEL_BSP_MAX_EXPORT_BATCH_SIZE` | 512 |
| Seconds between sends (`送出間隔設定する`) | `OTEL_BSP_SCHEDULE_DELAY` (milliseconds) | 5 |

The ways of sending are 「OTLP」 (to the collector), 「表示」 (print one OTLP JSON line per span, for `console`), 「記憶」 (keep them for `記録済区間取得する`, for tests) and 「無」 (nothing).

## HTTP server and client

`「OTel/HTTP計測」 を 読み込む` measures suru-lang/http.

```
「OTel」 を 読み込んで 使う
「OTel/HTTP計測」 を 読み込む
「HTTP」 を 読み込む

計測器 で HTTP内の要求 を 案内する は HTTP内の応答 の 動作
計 で 要 を 案内する とは 以下の手順です
  値段 とは 計 から 「値段を調べる」 を 要 に 値段調査すること で HTTP計測内の要求子区間実行した 結果
  （「値段は 」 + （値段 を 文字列化する） + 「 円です」） を HTTP内の本文応答して 結果にする
  以上です

主処理する とは 以下の手順です
  計 とは 「屋台の店」 を 計測器作成した 結果
  8080 を （計 で （計 で 案内すること） を HTTP計測内のHTTP計測すること） で HTTP内の動作並行待受する
  以上です
```

1. **Server.** `（計 で 処理 を HTTP計測内のHTTP計測すること）` is a function of a request, used where `HTTP内の動作待受する` and the others want one. Each request gets a SERVER span named after the method (like 「GET」) that continues the trace of its `traceparent` header. The handler gets the request with the traceparent of the server span, so `計 から 名前 を 要 に f で HTTP計測内の要求子区間実行する` makes a child span.
2. **Client.** `区 で 要求 を HTTP計測内の計測送付する` sends a request of 「HTTP/クライアント」 in a CLIENT span, a child of `区`, with the `traceparent` header of that span. `区 で url を 計測取得する` and `区 で url に 本文 を 計測投稿する` are GET and POST.
3. **Attributes.** http.request.method, url.path (server), url.full (client, without the user, the query and the fragment), url.scheme, server.address, server.port, user_agent.original (server), network.protocol.version and http.response.status_code. A server span is ERROR for 500 or more and a client span for 400 or more, with error.type set to the status code.

The whole example is [例/店.suru](例/店.suru). Run it with `kumu 実行 例/店.suru` (or with `OTEL_TRACES_EXPORTER=console` to print the spans without a collector) and open http://localhost:8080/.

## 屋台

`「OTel/屋台計測」 を 読み込む` measures the routes of 屋台.

```
8080 を （計 で 道群 を 屋台計測内の屋台計測付けする） で 屋台開店する
```

1. **Spans named after the route.** `計 で 道群 を 屋台計測付けする` wraps every handler in a SERVER span named like 「GET /品/:番号」, with http.route. It can be put together with other wrappers, like `計 で （道群 を 記録中継すること で 中継付けする） を 屋台計測付けする`.
2. **Child spans in handlers.** `計 から 名前 を c に f で 屋台計測内の屋台子区間実行する` makes a child span of the server span of the 文脈 `c`.
3. **As a wrapper.** `道群 を （計 で 屋台計測内の屋台計測中継すること） で 中継付けする` also works, but the span is named only after the method, because a wrapper does not know the route. A request that matches no route is not measured.

## Decisions

### Tracing

1. **The name is 「OTel」.** Like 「HTTP」 and 「JSON」, the library is named after the standard. The words inside are Japanese: a span is 区間, a trace 追跡, an attribute 属性, an event 出来事 and a tracer 計測器.
2. **Spans are values; what changes is in a box.** A `区間` is a record. Its attributes, events and status are kept in a box of 「スレッド」, so setting them is an action and works from any thread.
3. **The context is passed by hand.** Suru has no hidden per-thread state, so the span (`区`) or the tracer (`計`) is an argument, as in `区 から 「子」 を f で 子区間実行する`. Across programs, the context is the W3C `traceparent` header.
4. **Runtime errors are recorded and raised again.** `区間実行する` and the others catch a runtime error with `試行する`, add an 「exception」 event with exception.message, set the status ERROR, end the span, and raise the same error again, so the program behaves as without tracing.
5. **The parent's sampling is followed.** A new trace is always sampled. A span that continues a traceparent whose flags say "not sampled" is not sent, but the trace ID is passed on with the same flags.
6. **IDs come from the OS.** Trace IDs (16 bytes) and span IDs (8 bytes) are random bytes from `getentropy`, written as lowercase hex. Times are nanoseconds since 1970 from `clock_gettime`, kept as whole numbers.
7. **Attribute values.** Strings, numbers (whole numbers are intValue, others doubleValue), booleans, and 十進 decimals, which are sent as strings so that no digits are lost.

### Sending

1. **OTLP/HTTP with JSON.** Spans are POSTed as the JSON of ExportTraceServiceRequest, with IDs as hex strings and times as strings of nanoseconds. gRPC and protobuf are not used, so no other library is needed.
2. **A thread sends in batches.** With 「OTLP」, ended spans go into a channel. A thread sends them when 512 have gathered, when the timer (5 seconds) ticks and when `計測終了する` is called. Spans ended after `計測終了する` are dropped.
3. **A failed send does not stop the program.** If the collector cannot be reached, a line 「OTel: … に送れませんでした(…)」 is written to standard error and those spans are dropped. Connecting and each receive wait at most 10 seconds.
4. **The environment variables of OpenTelemetry are read.** The names and meanings follow the OpenTelemetry specification, so the same settings work as for other languages. The names in the environment win over the name in the program.
5. **「表示」 flushes each line.** The console way prints with `続表示する`, so lines appear at once even from the threads of a server.

### HTTP

1. **Wrapping, not changing the handlers.** The server is measured by wrapping the handler function, and 屋台 by wrapping each route, so handlers without spans keep working as they are.
2. **The handler sees the server span in the request.** The request passed to the handler has its traceparent header replaced by the server span's, so child spans need only the request (or the 文脈).
3. **Personal data is not recorded.** The query string, request headers other than User-Agent, cookies and bodies are not recorded, because they can hold personal data, account numbers or keys. url.full of the client leaves out the user name and password. Add what is needed with `属性設定する` yourself.
4. **Attribute names follow the semantic conventions.** The names are those of the stable OpenTelemetry semantic conventions for HTTP, so dashboards for other languages work. Methods outside the known ones become 「_OTHER」, with http.request.method_original.
5. **Where it does not run.** The small Suru for microcontrollers has no threads or sockets, so this library is not for it.

## API documentation

The API documentation is made from the comments in `OTel.suru`, `HTTP計測.suru` and `屋台計測.suru`: the head comment of each file and the comment right above each public definition, written in English.

```sh
kumu 文書                                                            # writes docs/api/
pip install -r docs/requirements.txt && sphinx-build docs docs/_build   # HTML in docs/_build
```

On every build, Read the Docs downloads kumu 0.15.0, runs `kumu 文書 --出力 docs/api` and then Sphinx, so the generated pages are not committed.

## Tests

```sh
kumu 試験
kumu 点検
```

`試験/` has the tests: spans, attributes, events, errors and traceparent (`区間.suru`), sending to a small collector made with the HTTP server, in batches, on the timer and when it cannot be reached, and the environment variables (`送出.suru`), the HTTP server and client (`HTTP計測.suru`) and 屋台 (`屋台計測.suru`). On Linux the CI also starts a real OpenTelemetry Collector, runs 例/店.suru and checks the spans it receives.

## Future candidates

- Metrics (counters and histograms, such as http.server.request.duration) and logs.
- Sampling by ratio (`OTEL_TRACES_SAMPLER=traceidratio`).
- The W3C `baggage` header.
- Attributes of the semantic conventions for generative AI (gen_ai.*) for calls to LLMs, and for databases (db.*) for suru-lang/db.
- Span links, and attributes with lists as values.

## License

MIT License. See [LICENSE](LICENSE).
