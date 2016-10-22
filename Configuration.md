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

### Modifying JSON encodding opts

```clj
(m/create
  (-> m/default-options
      (assoc-in
        [:formats "application/json" :encoder-opts]
        {:bigdecimals? true})))
```

or using helpers:

```clj
(m/create
  (-> m/default-options
      (m/with-encoder-opts 
        "application/json"
        {:bigdecimals? true})))
```

* [ ] modifying JSON encoding options
* [ ] loose matching on content-type
* [ ] disabling decoding
* [ ] selecting formats
* [ ] creating a new format
* [ ] using Streaming JSON or Transit

### Evil Global State

Currently, Cheshire only allows new encoders to be defined via a multimethod. This is bad as multimethods are backed by a [global state] (https://github.com/clojure/clojure/blob/bc186508ab98514780efbbddb002bf6fd2938aee/src/jvm/clojure/lang/MultiFn.java#L58-L68). See [#77](https://github.com/dakrone/cheshire/issues/77) for details.
