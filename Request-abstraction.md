Would be good to specify in an SRFI.

* Should contain a fully pre-parsed URI, so that applications/middleware don't all parse it in a slightly different way.
* The fully parsed URI should be the easy/obvious thing to access.
* Dispatching/routing libraries should use it.
* Less-fully-parsed and raw versions of the URI should remain accessible via specialized procedures for people who need them.