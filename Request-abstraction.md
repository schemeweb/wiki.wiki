Would be good to specify in an SRFI.

## Request object

* Should contain a fully pre-parsed URI, so that applications/middleware don't all parse it in a slightly different way.
* The fully parsed URI should be the easy/obvious thing to access.
* Dispatching/routing libraries should use it.
* Less-fully-parsed and raw versions of the URI should remain accessible via specialized procedures for people who need them.
* Specification at [[URI representation]]

## Request handler procedure

Calling convention could be just:

    (my-request-handler env) => (http-status http-header-alist response-body) or #f

Env would be an object representing both the request and the response. Clack in Common Lisp has that.

Simple applications could return the full HTTP response as above. More demanding applications could use procedures to immediately write headers and/or body in the request handler itself.