In principle, most of the popular URI schemes (HTTP, FTP, etc.) are based on a common URI syntax which is itself a specialization of an even more generic URI syntax. In practice, things are so complicated that it may be best to have a separate object for each URI scheme. Peter Bex knows a lot about the edge cases and compatibility problems with URIs.

Should URI objects be mutable or immutable? Discussion ongoing on mailing list.

## Generic URI

   (make-generic-uri)

## FTP URI

## HTTP/HTTPS URI

### Procedure  make-http-uri

    (make-http-uri <keyword arguments...>)

Keyword arguments:

username: <string or #f>

password: <string or #f>

host: <string of #f>

port: <positive integer or string/symbol or #f>

path:

* list of zero or more strings
* the first string is usually "/"
* may contain zero-length strings "" given in "fully decoded" friendly URL syntax

query:

* association list mapping strings to strings
* what to do with duplicate keys?

### Procedure uri-raw-path-as-list

### Procedure uri-raw-path-as-string

### Procedure uri-raw-query-as-alist

### Procedure uri-raw-query-as-string

## Mailto URI

## SSH URI