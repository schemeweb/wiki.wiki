Backend webdev in Scheme.

## HTTP Server

### GNU Guile

#### stdlib approach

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

#### Asynchronous with guile-fibers

It rely on similar interface, here is an example code:

```scheme
(use-modules (fibers web server))

(define (router request request-body)
  (values headers response-body))

(run-server router)
```

The problem with that interface is that, as of yet, the web server is not configurable.

#### Asynchronous cuirass approach

[cuirass](https://git.savannah.gnu.org/git/guix/guix-cuirass.git) doesn't rely in fibers run-server instead it implement its own backend where each client is handled by a fiber (coroutine). The high level interface is the same.

#### GNU Artanis

### Chicken Spiffy

Here is an example code for achieving the same using Spiffy:

```scheme
(import spiffy intarweb uri-common)

(vhost-map `(("example.com"
               . ,(lambda (continue)
                    (let* ((old-u (request-uri (current-request)))
                           (new-u (update-uri old-u host: "www.example.com")))
                      (with-headers `((location ,new-u))
                        (lambda () (send-status 'moved-permanently))))))
             ("www.example.com" . ,(lambda (continue) (continue)))))

(start-server)
```

### Racket

## CGI et al.

...

## HTTP Client

### GNU Guile

The interface is straigthforward:

```scheme
(http-get "https://gnu.org" [socket])
```

That is you can pass an existing open socket or leave it and it will open a socket for you.