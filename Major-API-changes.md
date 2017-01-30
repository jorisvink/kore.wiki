# Major API changes

This page details any major API changes done to Kore in chronologic order.

Use this to find what has changed since your release of Kore and new releases.

### 2017-01-30

* kore_websocket_establish() changed.
```
void kore_websocket_handshake(struct http_request *req, const char *onconnect, const char *onmessage, const char *ondisconnect)
```