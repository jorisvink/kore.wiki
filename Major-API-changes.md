# Major API changes

This page details any major API changes done to Kore in chronologic order.

Use this to find what has changed since your release of Kore and new releases.

### 2018-04-09

* kore_parent_configure() changed.
```
void kore_parent_configure(int argc, char **argv)
```

### 2018-02-14

* http_request_new() has been made private.
* http_request_header() its out parameter has been constified.

### 2018-01-16

* http_populate_get() is deprecated, use http_populate_qs().

### 2017-03-24

* large pgsql changes.
* kore_pgsql_init() introduced.
* kore_pgsql_bind_request() introduced.
* kore_pgsql_bind_callback() introduced.
* kore_pgsql_query_init() renamed to kore_pgsql_setup().

### 2017-03-06

* kore cli tools like kore build, kore run are moved to a new binary named "kodev".
* asset checksums are now SHA256 from SHA1, the names of these symbols have changed from sha1 -> sha256.

### 2017-01-01

* kore_preload() renamed to kore_parent_configure()
* kore_onload() renamed to kore_worker_configure()

### 2017-01-30

* kore_websocket_establish() changed.
```
void kore_websocket_handshake(struct http_request *req, const char *onconnect, const char *onmessage, const char *ondisconnect)
```