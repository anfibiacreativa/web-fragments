---
'web-fragments': patch
---

fix(gateway): don't let a failing fragment response body terminate the Node.js process

`getNodeMiddleware` piped fragment response bodies into the Node.js response with `pipe()`, which doesn't handle errors. When a body failed halfway (the fragment server dropped the connection, or a fetcher's body stream errored), the unhandled `'error'` event terminated the process, taking the gateway down for every user. It now uses `stream.pipeline()`. The failed response is aborted (its headers were already sent) and the error is logged, while the gateway keeps serving. When a client disconnects mid-response, the fragment body is now cancelled instead of being read to the end.
