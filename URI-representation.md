In principle, most of the popular URI schemes (HTTP, FTP, etc.) are based on a common URI syntax which is itself a specialization of an even more generic URI syntax. In practice, things are so complicated that it may be best to have a separate object for each URI scheme. Peter Bex knows a lot about the edge cases and compatibility problems with URIs.

Should URI objects be mutable or immutable? Discussion ongoing on mailing list.

## Accessors supported by many URI schemes

### Procedure uri-username

### Procedure uri-password

### Procedure uri-host

### Procedure uri-port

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

### Common accessors

Supports the *uri-username*, *uri-password*, *uri-host* and *uri-port* accessors.

### Procedure uri-path

### Procedure uri-raw-path-as-list

### Procedure uri-raw-path-as-string

### Procedure uri-query

### Procedure uri-raw-query-as-alist

### Procedure uri-raw-query-as-string

## Mailto URI

### Procedure make-mailto-uri

    (make-mailto-uri <keyword arguments>)

Keyword arguments:

to: <string, or list of zero or more strings, or #f> -- the email addesses to send to

subject: <string or #f>

body: <string or #f>

The mailto syntax can encode arbitrary RFC 822 header fields. But [RFC 2368](https://tools.ietf.org/html/rfc2368) says that *Only the Subject, Keywords, and Body headers are believed to be both safe and useful.* In addition, the mailto scheme says that "body" is part of the "header" which is misleading terminology. So maybe it's better to have *subject* and *body* as their own arguments and not have a generic header argument.

### Procedure uri-mail-to

### Procedure uri-mail-subject

### Procedure uri-mail-body

## SSH URI

### Procedure make-ssh-uri

    (make-ssh-uri <keyword arguments>)

Keyword arguments:

username: <string or #f>

password: <string or #f>  -- do SSH URIs allow passwords?

host: <string or #f>

port: <positive integer or string/symbol or #f>

ssh-params: <alist or #f>

### Common accessors

Supports the *uri-username*, *uri-password*, *uri-host* and *uri-port* accessors.

### procedure uri-ssh-params

## Data URI

A data URI does not refer to a resource, but has the resource entity-body encoded within it.

Formats:


```
1. data:<media-type>,<%-escaped-octets>
2. data:<media-type>;base64,<base64-encoded-octets>
3. data:<media-type>;charset=<encoding>,<%-escaped-octets>
4. data:<media-type>;charset=<encoding>;base64,<base64-encoded-octets>
```

Constructor takes a media-type and a bytevector or string.
 * If the second argument is a bytevector
   * Generate %-encoding and base64 encoding and see which is shortest
   * Return format 1 or 2 accordingly
 * If the second argument is a string:
   * Encode in UTF-8
   * Generate %-encoding and base64 encoding and see which is shortest
   * Return format 3 or 4 accordingly

Accessors: media type, string-content, bytevector-content (better names needed)
