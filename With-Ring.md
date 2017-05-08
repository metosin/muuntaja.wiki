## Simplest thing that works

Let's create a Ring application that can read and write JSON, EDN and Transit.

```clj
(require '[muuntaja.middleware :as mw])

(defn handler [_]
  {:status 200
   :body {:ping "pong"}})

(def app (mw/wrap-format handler))

(def request {:headers {"accept" "application/json"}})

(->> request app)
; {:status 200,
;  :body #object[java.io.ByteArrayInputStream 0x1d07d794 "java.io.ByteArrayInputStream@1d07d794"],
;  :muuntaja/format "application/transit+json",
;  :headers {"Content-Type" "application/json; charset=utf-8"}}

(->> request app :body slurp)
; "{\"ping\":\"pong\"}"
```

## With Muuntaja instance

As previous, but with custom Transit options and a standalone Muuntaja.

```clj
(require '[cognitect.transit :as transit])
(require '[muuntaja.middleware :as mw])
(require '[muuntaja.core :as m])

;; custom Record
(defrecord Ping [])

;; transit handlers
(def write-handlers
  {Ping (transit/write-handler (constantly "Ping") (constantly {}))})

(def read-handlers
  {"Ping" (transit/read-handler (partial map->Ping))})

;; with Transit-options
(def muuntaja
  (m/create
    (update-in
      m/default-options
      [:formats "application/transit+json"]
      merge
      {:encoder-opts {:handlers write-handlers}
       :decoder-opts {:handlers read-handlers}})))

(defn endpoint [_]
  {:status 200
   :body {:ping (->Ping)}})

(def app (-> endpoint (mw/wrap-format muuntaja)))

(def request {:headers {"accept" "application/transit+json"}})

(->> request app)
; {:status 200,
;  :body #object[java.io.ByteArrayInputStream 0x3478e74b "java.io.ByteArrayInputStream@3478e74b"],
;  :muuntaja/format "application/transit+json",
;  :headers {"Content-Type" "application/transit+json; charset=utf-8"}}

(->> request 
     app 
     :body
     (m/decode muuntaja "application/transit+json"))
; {:ping #user.Ping{}}
```

## Middleware pipeline

Muuntaja doesn't catch formatting exceptions itself, but throws them instead. If you want to format those also, you need to split the `wrap-format` into parts.

```clj
(-> app
    (mw/wrap-format muuntaja))
```

can be written as:

```clj
(-> app
    ;; format the request
    (mw/wrap-format-request muuntaja)
    ;; format the response
    (mw/wrap-format-response muuntaja)
    ;; negotiate the request & response formats
    (mw/wrap-format-negotiate muuntaja))
```
Now you can add your own exception-handling mw between the `wrap-format-request` and `wrap-format-response`. It sees the request exceptions and it's results are written with the response formatter.

See example of real-life use from [compojure-api](https://github.com/metosin/compojure-api/blob/master/src/compojure/api/middleware.clj). It also uses the `mw/wrap-params` to merge the `:body-params` into `:params` to allow compojure destucturing syntax.

**: if you want to merge the `:body-params` into `:params`, add `mw/wrap-params` 