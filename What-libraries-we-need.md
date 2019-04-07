This is the suggested factoring of the web stack into libraries. Feel free to make changes. Let's discuss on the `schemeweb` mailing list.

## Below request level

### HTTP parsing

https://wiki.call-cc.org/eggref/5/intarweb

### HTTP server

### CGI

https://github.com/shirok/Gauche-makiki/blob/master/makiki/cgi.scm

### SimpleCGI

### FastCGI

### Crypto for HTTPS et.al.

### WebSockets

---

## HTTP request abstraction

This would be a good for a SRFI because the things below request level can be implemented in a plethora of different ways ([[Web server implementation types]]).

---

## Above request level

### URL parser, generator and representation

Need a way to have "full" decoding of URI components, but in a lossless way so the original component can be recovered if necessary.

### URL router/dispatcher

### JSON parser and generator

### XML/XHTML/HTML from S-expressions (SXML)

### XML/XHTML parser

### Tag soup HTML parser

### CSS from S-expressions

### HTML/CSS/anything else from text templates

### MIME type detector

### Scheme subset that compiles to JavaScript

Several options already?