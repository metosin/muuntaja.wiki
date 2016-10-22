Muuntaja is data-driven, allowing [mostly](#evil-global-state) everything to be defined via options. Muuntaja is created with `muuntaja.core/create` function. It takes either an existing Muuntaja instance, options-map or nothing as a parameter.

### Examples

```clj
(require '[muuntaja.core :as m])

;; with defaults
(def m (m/create))

;; with a muuntaja as prototype
(assert (= m (m/create m)))

;; with default options (same features, different instance)
(assert (not= m (m/create m/default-options)))
```

### Default options

```clj
{:extract-content-type-fn extract-content-type-ring
 :extract-accept-charset-fn extract-accept-charset-ring
 :extract-accept-fn extract-accept-ring

 :decode? (constantly true)
 :encode? encode-collections-with-override

 :default-charset "utf-8"
 :charsets #{"utf-8"}

 :default-format "application/json"
 :formats {"application/json" {:decoder [formats/make-json-decoder {:key-fn true}]
                               :encoder [formats/make-json-encoder]
                               :encode-protocol [formats/EncodeJson formats/encode-json]}
           "application/edn" {:decoder [formats/make-edn-decoder]
                              :encoder [formats/make-edn-encoder]
                              :encode-protocol [formats/EncodeEdn formats/encode-edn]}
           "application/msgpack" {:decoder [formats/make-msgpack-decoder {:keywords? true}]
                                  :encoder [formats/make-msgpack-encoder]
                                  :encode-protocol [formats/EncodeMsgpack formats/encode-msgpack]}
           "application/x-yaml" {:decoder [formats/make-yaml-decoder {:keywords true}]
                                 :encoder [formats/make-yaml-encoder]
                                 :encode-protocol [formats/EncodeYaml formats/encode-yaml]}
           "application/transit+json" {:decoder [(partial formats/make-transit-decoder :json)]
                                       :encoder [(partial formats/make-transit-encoder :json)]
                                       :encode-protocol [formats/EncodeTransitJson formats/encode-transit-json]}
           "application/transit+msgpack" {:decoder [(partial formats/make-transit-decoder :msgpack)]
                                          :encoder [(partial formats/make-transit-encoder :msgpack)]
                                          :encode-protocol [formats/EncodeTransitMessagePack formats/encode-transit-msgpack]}}}
```

## Custom options

As options are just data, vanilla Clojure can be used to modify them. Options are sanity checked at creation time, producing (human readable) errors. There are also few helpers for the common-case option transformations in `muuntaja.core`: `transform-format-options`, `no-decoding`, `no-encoding`, `no-protocol-encoding`, `with-decoder-opts`, `with-encoder-opts` and `with-formats`. See [docs](http://metosin.github.com/muuntaja) for details.

## Examples

### Modifying JSON encoding opts

Easiest way is to add a `:encoder-opts` key to the format with the options
map as the value.

```clj
(def m
  (m/create
    (-> m/default-options
        (assoc-in
          [:formats "application/json" :encoder-opts]
          {:key-fn (comp str/upper-case name)}))))

(slurp (m/encode m "application/json" {:kikka 42}))
;; "{\"KIKKA\":42}"
```
       
Same using helpers:

```clj
(def m
  (m/create
    (-> m/default-options
        (m/with-encoder-opts
          "application/json"
          {:key-fn (comp str/upper-case name)}))))
```

### Using selected-formats

Supporting only `application/edn` and `application/transit+json` formats.

```clj
(def m
  (m/create
    (-> m/default-options
        (update
          :formats
          select-keys
          ["application/edn"
           "application/transit+json"]))))
;; clojure.lang.ExceptionInfo Invalid default format application/json 
```

Ups. That didn't work. The `:default-format` is now illegal. This works:

```clj
(def m
  (m/create
    (-> m/default-options
        (update
          :formats
          select-keys
          ["application/edn"
           "application/transit+json"])
        (assoc :default-format "application/edn"))))
```

Same using helpers:

```clj
(def m
  (m/create
    (-> m/default-options
        (m/with-formats
          ["application/json"
           "application/edn"]))))
           
(:default-format m)
; "application/edn"  
```

### Disabling decoding

We have to remove `:decoder` key from all formats.

```clj
(def m
  (m/create
    (-> m/default-options
        (update :formats #(into 
                           (empty %) 
                           (map (fn [[k v]] 
                                  [k (dissoc v :decoder)]) %))))))

(m/encoder m "application/json")
;; #object[...]

(m/decoder m "application/json")
;; nil
```

Same using helpers:

```clj
(def m
  (m/create
    (-> m/default-options
        m/with-no-decoding)))
```

### Using Streaming JSON and Transit encoders

To be used with Ring 1.6.0+, with Pedestal & other streaming libs. We have
to change the `:encoder` of the given formats:

```clj
(require '[muuntaja.formats :as formats])

(def m
  (m/create
    (-> m/default-options
        (assoc-in
          [:formats "application/json" :encoder 0]
          formats/make-streaming-json-encoder)
        (assoc-in
          [:formats "application/transit+json" :encoder 0]
          (partial formats/make-streaming-transit-encoder :json))
        (assoc-in
          [:formats "application/transit+msgpack" :encoder 0]
          (partial formats/make-streaming-transit-encoder :msgpack)))))

(m/encode m "application/json" {:kikka 2})
;; <<StreamableResponse>>

(slurp (m/encode m "application/json" {:kikka 2}))
; "{\"kikka\":2}"
``` 

### Loose matching on content-type

If, for some reason, you want use the RegExps to match the content-type (like
`ring-json`, `ring-transit` & `ring-middleware-format` do. We need just to add
a `:matches` key to format with a regexp as a value. The following procudes loose
matching like in `ring-middleware-format`:

```clj
(def m
  (m/create
    (-> m/default-options
        (assoc-in [:formats "application/json" :matches] #"^application/(.+\+)?json$")
        (assoc-in [:formats "application/edn" :matches] #"^application/(vnd.+)?(x-)?(clojure|edn)$")
        (assoc-in [:formats "application/msgpack" :matches] #"^application/(vnd.+)?(x-)?msgpack$")
        (assoc-in [:formats "application/x-yaml" :matches] #"^(application|text)/(vnd.+)?(x-)?yaml$")
        (assoc-in [:formats "application/transit+json" :matches] #"^application/(vnd.+)?(x-)?transit\+json$")
        (assoc-in [:formats "application/transit+msgpack" :matches] #"^application/(vnd.+)?(x-)?transit\+msgpack$"))))

((:negotiate-content-type m) "application/vnd.foobar+json; charset=utf-8")
;; #muuntaja.core.FormatAndCharset{:format "application/json", :charset "utf-8"}
```

### Creating a new format

...

### Evil Global State

Currently, Cheshire only allows new encoders to be defined via a multimethod. This is bad as multimethods are backed by a [global state] (https://github.com/clojure/clojure/blob/bc186508ab98514780efbbddb002bf6fd2938aee/src/jvm/clojure/lang/MultiFn.java#L58-L68). See [#77](https://github.com/dakrone/cheshire/issues/77) for details.
