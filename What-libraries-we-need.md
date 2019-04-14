This is the suggested factoring of the web stack into libraries. Feel free to make changes. Let's discuss on the `schemeweb` mailing list.

## Below request level

### HTTP parsing

https://wiki.call-cc.org/eggref/5/intarweb

### HTTP client

https://wiki.call-cc.org/eggref/5/http-client

* Not really needed for the server but a de-facto standard HTTP client would be useful anyway.

### HTTP server/CGI/SCGI/FastCGI

(These are collected on the [[Web server implementation types]] page)

### Crypto for HTTPS et.al.

https://weinholt.se/industria/ (crypto implementations in R6RS)

### WebSockets

https://wiki.call-cc.org/eggref/4/websockets | https://bitbucket.org/thomashintz/websockets/src

---

## HTTP request abstraction

This would be a good for a SRFI because the things below request level can be implemented in a plethora of different ways ([[Web server implementation types]]).

Draft specification on the [[Request abstraction]] page.

---

## Above request level

### URL percent encoding

https://github.com/fourthbit/spheres/blob/master/spheres/net/url.scm

### Fully generic URI parser, generator and representation

https://bugs.call-cc.org/browser/project/release/5/uri-generic/trunk

### Friendly parser, generator and representation for common URI schemes

https://bugs.call-cc.org/browser/project/release/5/uri-common/trunk

* Should build on the generic URI library.
* Full decoding of URI components (e.g. turn `%3A` into `:`).
* Keep the original generic URI around so users can still access it for specialized uses.
* Encoding of querystrings should default to `x-www-form-urlencoded` but with a customizable separator (ampersand versus semicolon, etc)

### URL router/dispatcher

https://docs.racket-lang.org/web-server/dispatch.html

Arthur and Peter (@ecraven) each have a domain-specific language for this.

### MIME type detector

https://github.com/fourthbit/spheres/blob/master/spheres/net/mime-types.scm

https://github.com/mime-types/mime-types-data

### MIME parser and generator

https://docs.racket-lang.org/net/mime.html

https://github.com/fourthbit/spheres/blob/master/spheres/net/mime.scm

### JSON parser and generator

https://akkuscm.org/packages/(macduffie%20json)/

https://akkuscm.org/packages/(thunknyc%20json)/

https://akkuscm.org/packages/json-tools/

https://github.com/fourthbit/spheres/blob/master/spheres/dataformat/json.scm

### XML/XHTML/HTML from S-expressions (SXML)

* The [SSAX](http://ssax.sourceforge.net/) project.

### XML/XHTML parser

### Tag soup HTML parser

chibi-html-parser ([code tar.gz](http://snow-fort.org/s/gmail.com/alexshinn/chibi/html-parser/0.5.7/chibi-html-parser-0.5.7.tgz) | [docs](http://snow-fort.org/s/gmail.com/alexshinn/chibi/html-parser/0.5.7/index.html))

### CSS from S-expressions

SCSS from WebIt!, ported to CHICKEN:

https://wiki.call-cc.org/eggref/5/scss | https://bitbucket.org/DerGuteMoritz/scss/src

### HTML/CSS/anything else from text templates

### Scheme subset that compiles to JavaScript

Available options in 2012: http://ceaude.twoticketsplease.de/js-lisps.html

### React/Elm Architecture/Virtual DOM in Scheme

See [frontend](./frontend)
