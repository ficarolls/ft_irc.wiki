# Technical requirements

## Implementation requirements

* Forking is not allowed. All I/O operations must be **non-blocking**.
* Only **1** `poll()` (or equivalent) can be used for handling all these operations (`read`, `write`, but also `listen`, and so forth).
> Because you have to use non-blocking file descriptors, it is possible to use `read`/`recv` or `write`/`send` functions with no `poll()` (or equivalent), and your server wouldn’t be blocking. But it would consume more system resources. Thus, if you try to `read`/`recv` or `write`/`send` in any file descriptor without using `poll()` (or equivalent), your grade will be 0.
* Communication between client and server has to be done via **TCP/IP** (v4 or v6).
