Backend webdev in Scheme.

## HTTP Server approach

### GNU Guile

GNU Guile default web server is synchronous. Here how one usually use it:

```scheme
(define (index)
  (values '((content-type . (text/html)))
          (lambda (port) (sxml->html sxml port))))

(define (handler request body)
  (match (cons (request-method request) (request-path-components request))
    (('GET) (index))
    (('GET "post") (post))
    (('GET "static" path ...) (render-static-asset path))
    (_ (not-found (uri->string (request-uri request))))))

(run-server handler)
```

Another more direct example taken from the [Guile manual](https://www.gnu.org/software/guile/manual/html_node/Web-Examples.html#Web-Examples) where the body is a string:

```scheme
(use-modules (web server))

(define (hello-world-handler request request-body)
  (values '((content-type . (text/plain)))
          "Hello World!"))

(run-server hello-world-handler)
```

The handler has the following interface:

```scheme
(define (handler request request-body)
  (values headers response-body))

(run-server handler)
```

Where `headers` is an association list with the headers and `response-body` is a string or a procedure that takes a port as first argument. GNU Guile doesn't support streaming response but it could be done with the above interface.

### Chicken Spiffy

### Racket

## CGI et al.

...

## Others

???