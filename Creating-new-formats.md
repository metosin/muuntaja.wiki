Formats are presented as Clojure maps, registered into options under `:formats` with format name as a key.
Format maps can the following optional keys:

* `:decoder` a function (or a function generator) to parse an InputStreams into Clojure data structure. If the key is missing or value is `nil`, no decoding will be done.
* `:encoder` a function (or a function generator) to encode Clojure data structures into an `InputStream` or to `muuntaja.protocols/Stremable`. If the key is missing or value is `nil`, no encoding will be done.
* `:decoder-opts` extra options maps for the decoder function generator.
* `:encoder-opts` extra options maps for the encoder function generator.
* `:matches` a regexp for additional matching of the content-type in request negotiation. Added for legacy support
(both ring-middleware-format & ring-json use these), e.g. `#"^application/(.+\+)?json$"`. Results of the regexp are memoized against the given content-type for near constant-time performance.
* `:encode-protocol` vector tuple of protocol name and function that can be used to encode a data.

## Example of a new format

```clj
(require '[muuntaja.formats :as formats])
(require '[clojure.string :as str])

(def streaming-upper-case-json-format
  {"application/upper-json"
   {:decoder [formats/make-json-decoder {:keywords? false, :key-fn str/upper-case}]
    :encoder [formats/make-streaming-json-encoder]}})
```

### Using it:

```clj
(require '[muuntaja.core :as m])

(def m (m/create
         (-> m/default-options
             (update :formats merge streaming-upper-case-json-format))))

(->> {:kikka 42}
     (m/encode m "application/json")
     (m/decode m "application/upper-json"))
; {"KIKKA" 42}
```

### Function generators

Instead of providing direct encoder/decoder functions, one can provide [Duct](https://github.com/duct-framework/duct)-style function generator as a vector of the following elements:
1) a function of `options => encoder/decoder` (mandatory)
2) default options (optional)

To make overriding the default options easier in the call site, separate `:decode-opts` & `:encode-opts`
can be used. They are merged on top of the default options.

```clj
(def m (m/create
         (-> m/default-options
             (assoc-in [:formats "application/json" :decoder-opts] {:key-fn str/upper-case}))))

(->> {:kikka 42}
     (m/encode m "application/json")
     (m/decode m "application/json"))
; {"KIKKA" 42}
```

#### Decoder examples

```clj
;; a function
{:decoder #(cheshire.core/parse-stream (java.io.InputStreamReader. %))}

;; generator without opts
{:decoder [muuntaja.formats/make-json-decoder]}

;; generator with default opts
{:decoder [muuntaja.formats/make-json-decoder {:key-fn true}]}

;; generator with default & client opts
{:decoder [muuntaja.formats/make-json-decoder {:key-fn true}]
 :decoder-opts {:key-fn false, :bigdecimals? true}}
```
