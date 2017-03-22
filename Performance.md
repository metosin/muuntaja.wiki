## Background

Muuntaja has been built with performance in mind, while still doing mostly everything in Clojure:

* single middleware/interceptor for all formats (instead of stacked middleware)
* avoid run-time regexps
* avoid dynamic bindings
* avoid Clojure destructuring
* (Java-backed) memoized content negotiation
* use field access instead of hash-lookups
* keep all core functions small enough to enable JVM Inlining
* unroll generic functions (like `get-in`)
* use streaming when possible

Muuntaja also ships with a custom JSON encoder/decoder, directly on top of [Jackson Databind](https://github.com/FasterXML/jackson-databind), which is much faster than Cheshire, encoding is up to 4x faster. Not battle tested, so by default - Cheshire is used.

The codebase contains the performance test, done using [Criterium](https://github.com/hugoduncan/criterium) under the `perf` Leiningen profile with a 2013 Mackbook pro.

**NOTE:** Tests are not scientific proof and may contain errors. If you have idea how to test things better, please poke us.

## Middleware

Muuntaja is tested against the current common ring-based formatters. It's fastest in [all tests](https://github.com/metosin/muuntaja/blob/master/test/muuntaja/core_perf_test.clj).

* `[ring/ring-json "0.4.0"]` & `[ring-transit "0.1.6"]`
  * provide ok performance by default, but only provide a single format. Stacking these separate middleware makes the pipeline slower.
  * Muuntaja is 2x faster with <1K messages
  * similar perf on large messages
  * Muuntaja is 2-3x faster on all message sizes when `muuntaja.json` is used
* `[ring-middleware-format "0.7.0"]`
  * has really bad defaults:
     * with 1K JSON, Muuntaja is 10-20x faster (depending on the JSON encoder used)
     * with 100k JSON, Muuntaja is still 2-4x faster
  * with tuned r-m-f options
     * with <1K messages, Muuntaja is still much faster
     * similar perf on large messages
     * Muuntaja is much faster on all message sizes when `muuntaja.json` is used

writing directly to stream provides similar perf, and it's not on by default (waiting for Ring 1.6.0 to finalize).

### JSON
![perf-json-relative](https://raw.githubusercontent.com/wiki/metosin/muuntaja/perf/perf-json-relative.png)
![perf-json-relative2](https://raw.githubusercontent.com/wiki/metosin/muuntaja/perf/perf-json-relative2.png)
![perf-json](https://raw.githubusercontent.com/wiki/metosin/muuntaja/perf/perf-json.png)

## Transit
![perf-transit](https://raw.githubusercontent.com/wiki/metosin/muuntaja/perf/perf-transit.png)
![perf-transit-relative](https://raw.githubusercontent.com/wiki/metosin/muuntaja/perf/perf-transit-relative.png)

## Interceptors

Pedestal:
 * `io.pedestal.http.content-negotiation/negotiate-content` for content negotiation
 * `io.pedestal.http.body-params/body-params` for decoding the request body
 * `io.pedestal.http/json-body`, `io.pedestal.http/transit-json-body` etc. to encode responses

Muuntaja:
 * `muuntaja.interceptor/format-negotiate` for content negotiation
 * `muuntaja.interceptor/format-request` for decoding request body
 * `muuntaja.interceptor/format-response` to encode responses
 * `muuntaja.interceptor/format` all on one step

![interceptor-perf-json-relative2](https://raw.githubusercontent.com/wiki/metosin/muuntaja/perf/interceptors-perf-json-relative.png)
![interceptor-perf-json-relative](https://raw.githubusercontent.com/wiki/metosin/muuntaja/perf/interceptors-perf-json.png)

## Hand-crafted encoding

To enable hand-crafted responses, encode `Records` that satisfy the `:encode-protocol` defined for the given format (in the options) and write the encoding function yourself.

```clj
(defrecord Hello [^String name]
  json-format/EncodeJson
  (encode-json [_ charset]
    ;; provide a byte-stream with the charset
    ))
```

## TODO

* Muuntaja uses 3rd party libs for the actual encoding/decoding. We could go through these & PR if there are any big wins available.
