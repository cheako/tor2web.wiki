Tor2web Design Documentation.

* Inserts banner after body tag for html content.
* Upgrades requests to 1.1 and sets connection keep-alive, then pools connections.
* Proxy to socks backend.
* Supports different error pages for socks reply, including two extended replys specific to a [1]patched version of tor.

1. https://github.com/globaleaks/Tor2web/blob/master/contrib/torpatch

Translators needed:
* chunked to plain, only for http 1.0 and b through d
* br to plain
* gzip to plain
* deflate to plain

Notes:
    Potential ideal headers.
Accept-Encoding: br;q=1.0, gzip;q=0.8, deflate;q=0.3, *;q=0.1