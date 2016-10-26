## Background

Muuntaja has been built with performance in mind, while still doing everything in Clojure:

* single middleware/interceptor for all formats (instead of stacked middleware)
* avoid run-time regexps
* avoid dynamic bindings
* (Java-backed) memoized content negotiation
* use field access instead of hash-lookups
* keep all core functions small enough to enable JVM Inlining
* unflatten generic functions (like `get-in`)
* use streaming when possible

The codebase contains the performance test, done using [Criterium](https://github.com/hugoduncan/criterium) under the `perf` Leiningen profile with a 2013 Mackbook pro. Tests are not scientific proof and may contain errors. If you have idea how to test things better, please poke us.

## Results

Muuntaja is tested against the current common ring-based formatters: `ring-middleware-format`, `ring-json` and `ring-transit`. It's fastest in [all tests](https://github.com/metosin/muuntaja/blob/master/test/muuntaja/core_perf_test.clj).

* both `ring-json` & `ring-transit` provide good performance, but only provide a single format. Stacking these separate middleware  makes the pipeline slower.
* tested against `ring-middleware-format`:
  * with 1k JSON messages, Muuntaja is 10x faster
  * with 100k JSON, Muuntaja it still 2x faster.

writing directly to stream provides better perf, but it's not on by default (waiting for Ring 1.6.0 to finalize)

### JSON
![perf-json-relative](https://raw.githubusercontent.com/wiki/metosin/muuntaja/perf/perf-json-relative.png)
![perf-json](https://raw.githubusercontent.com/wiki/metosin/muuntaja/perf/perf-json.png)

## Transit
![perf-transit](https://raw.githubusercontent.com/wiki/metosin/muuntaja/perf/perf-transit.png)
![perf-transit-relative](https://raw.githubusercontent.com/wiki/metosin/muuntaja/perf/perf-transit-relative.png)

## Hand-crafted encoding

To enable hand-crafted responses, encode `Records` that satisfy the `:encode-protocol` defined for the given format (in the options) and write the encoding function yourself.

There is also a new low-level JSON encoder (in `muuntaja.json`) directly on top of [Jackson Databind](https://github.com/FasterXML/jackson-databind). It can emit JSON up to 5x faster than `[cheshire "5.6.3"]`.

```clj
(require '[muuntaja.json :as json])

(defrecord Hello [^String name]
  formats/EncodeJson
  (encode-json [_ charset]
    (json/byte-stream
      (doto (json/object)
        (.put "hello" name))
      charset)))
```

## TODO

* Muuntaja uses 3rd party libs for the actual encoding/decoding. We could go through these & PR if there are any big wins available.