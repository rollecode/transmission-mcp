### 1.1.2: 2026-12-25

* Show where access goes on login page
* Block other sites from framing login page
* Hide server paths from error replies

### 1.1.1: 2026-12-08

* Fix leaked connections hanging the server

### 1.1.0: 2026-10-02

* Page results larger than 20 000 tokens
* Add get_result_page to page, filter and narrow them

### 1.0.2: 2026-09-28

* Keep idle sessions for 24 hours

### 1.0.1: 2026-09-19

* Report its own name, not Cronometer's

### 1.0.0: 2026-09-15

* Every Transmission RPC method as a tool
* Speaks snake_case or kebab-case, probed once
* torrent-set exposes every documented mutator
* torrent-get returns every field by default
* Readable status names beside the raw values
* Coverage test fails if the spec grows a method