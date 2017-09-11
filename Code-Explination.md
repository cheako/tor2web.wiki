1. tor2web.c: Start
1. globals.c: Global(s) set initial values, `WRITE_FDSET`.
1. conf.c:258: Process Command Line `getopt_long`, this edits the config processing rules "by index".
1. ini.c: `ini_parse()`, 3rd party ini processor aims to be compatible with Python's.
1. conf.c: `handles[]`, Array of instructions for how to handle each config option by name.  See `handler()`.
1. gnutls.c: Initialize SSL, load key and cert, set priority.  TODO: dh params.
1. sockets.c: Initialize `read_fdset`, `sockets_create_listener(listener_ipv4)`, non-blocking.
1. sockets.c: `sockets_select(30 second timeout)`, calls from static big array `fd_closures` the `can` function for that index/fd passing it pointer to that `fd_closures` index and number.
1. sockets.c: `listener_can()`, Accepts and populates `fd_closures` for new connection.
1. gnutls.c: `tlssession_start(int fd)`, creates the SSL connection and kicks off the handshake.
1. gnutls.c: `tlssession_can()`, non-blocking with gnutls was tricky. TODO: Currently[Sep 11] just echos back.
1. gnutls.c: `gnutls_send()`, Pushes data onto a buffer for consumption at any rate by gnutls.