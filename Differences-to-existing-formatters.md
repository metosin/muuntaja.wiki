Both `ring-json` and `ring-middleware-format` tests have been ported to muuntaja to
verify behavior and demonstrate differences.

## Common changes

* By default, Keywords are used in map keys
  * good default for `clojure.spec` & `Schema`
* By default, requires exact string match on content-type
  * regex-matches can be enabled manually
* No in-built exception handling
  * Exceptions have `:type` of `:muuntaja.core/***`, catch them elsewhere
  * Add `muuntaja.middleware/wrap-exception` to catch 'em separately
* Does not merge `:body-params` to `:params`
  * Merging persistent HashMaps is slow.
  * If you need this functionality, add `muuntaja.middleware/wrap-params` to your mw-stack before `muuntaja.middleware/wrap-format`

## ring-json & ring-transit

* Supports multiple formats in a single middleware
* Returns Stream responses instead of Strings
* Does not populate the `:json-params`/`:transit-params`
  * If you need these, write your own middleware for this.

## ring-middleware-format

* Does not recreate a `:body` stream after consuming the body
* Multiple `wrap-format` (or `wrap-request`) middleware can be used in the same mw stack, first one acts, rest are no-op
* By default, encodes only collections (or responses with `:muuntaja.core/encode?` set)
* Reads the `content-type` from request headers (as defined in the RING Spec)
* Does not set the `Content-Length` header (done by the adapters)
* `:yaml-in-html` / `text/html` is not supported
* `:yaml` and `:msgpack` are not set on by default
