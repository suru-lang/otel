# 「OTel」

OpenTelemetry tracing for Suru: spans, W3C trace context (`traceparent`) and sending to a collector with OTLP/HTTP (JSON).
Write `「OTel」 を 読み込んで 使う` in your file. The HTTP server and client of suru-lang/http are measured with `「OTel/HTTP計測」`, and the 屋台 web framework with `「OTel/屋台計測」`.

- `「注文」 を 計測器作成する`: a tracer for the service 「注文」, set by the OTEL_… environment variables. End it with `計測終了する`.
- `計 から 名前 を f で 区間実行する` and `区 から 名前 を f で 子区間実行する`: run an action in a span.
- `区 に 鍵 と 値 を 属性設定する`, `出来事追加する`, `誤り設定する`: add to a running span.
- `8080 を （計 で 案内すること を HTTP計測内のHTTP計測すること） で HTTP内の動作待受する`: a SERVER span for every request.
- `計 で 道群 を 屋台計測内の屋台計測付けする`: a SERVER span named after the route for every 屋台 route.

See the [README](https://github.com/suru-lang/otel#readme) for the settings and the decisions.

```{toctree}
:maxdepth: 2
:caption: API
:glob:

api/*
```
