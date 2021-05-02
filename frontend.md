Review of existing work related to building frontend using Scheme
programming language.

## server-side rendering

The idea here is to render the html that will be used by the browser
in the server.

* Can [Hop](https://en.wikipedia.org/wiki/Hop_(software)) do this?

### Scheme XML

Scheme SXML looks like the following:

```scheme
(html
  (head
    (title "Hello, scheme web"))
  (body (@ (class "index"))
    (h1 "Hello, " (b "scheme") "web!")))
```

### Skribe

There is variation of that sxml syntax that is based on skribe reader
syntax that allows to easily embed tags inside strings delimited by
square brackets using a comma to escape the enclosing string.  The
above would be written in skribe syntax as follow:

```scheme
(html
  (head
    (title "Hello, scheme web"))
  (body (@ (class "index"))
    (h1 [Hello, ,(b [scheme]) web!])))
```

This is really interesting when (a lot of) html is written by hand,
which is not the case of modern web.

## client-side rendering

This is the *de facto* standard approach to do frontend webdev since
the last argument against it is not relevant anymore, that is search
engines are able to index frontend rendered fully client side.  Also,
the limitation of search engines is not applicable to the majority of
webdev that happens in walled gardens behind login pages
ie. entreprise applications. Those are not meant to be indexed by
search engines.

### forward.scm using BiwaScheme JavaScript intrepreter

- [website](https://hyperdev.fr/defunct-forward.scm/)
- [github](https://github.com/amirouche/defunct-forward.scm)
- [todomvc](https://github.com/amirouche/scheme-todomvc)

This is an experiment to get to understand how Elm does what it does.
The above todomvc is a direct port of Elm architecture that is purely
functional. It was described as cumbersome by its author and was later
revised to what became `forward.scm` framework. It rely on BiwaScheme.
HTML is described by SXML syntax. snabbdom JavaScript library is used
to patch the DOM. It support browser back button.

The gist of that approach is best described by the `%create-app` procedure:

```scheme
(define (%create-app container init view)
  (let ((model (init)))  ;; init model
    ;; create a procedure that allows to create new green threads
    (letrec ((spawn (lambda (timeout proc args)
                      (set-timeout (lambda () (apply (proc model spawn) args)) timeout)))
             ;; lambda used to wrap event callback
             (make-controller (lambda (proc)
                                (js-closure
                                 (lambda args
                                   (let ((new (apply (proc model spawn) args)))
                                     (when new
                                       (set! model new)
                                       (render)))))))
             ;; rendering pipeline
             (render (lambda ()
                       (let ((sxml (view model make-controller)))
                         (set! container (patch container (sxml->h sxml)))))))

      ;; change procedure allows to sneak into the app closure
      (lambda (proc)
        (let ((new (proc model spawn)))
          (when new
            (set! model new)
```

Its website try hard to explain how to use it. Later work based on
that approach revealed a race condition that was fixed by asking
controllers to return synchronous procedures dubbed transfomers.
See [ff.js](https://github.com/amirouche/ff.js#ffjs). As of yet
that work was not adapted to Scheme.

A Scheme interpreter would be the best solution to do client-side
rendering but [browser actually do not implement Tail Call
Optimization](https://git.io/fjmgw). Which makes the use of a Scheme
interpreter not pratical.

### ff.scm on chibi-scheme webassembly build

- [github](https://github.com/scheme-live/ff.scm)
- [website](https://scheme-live.github.io/ff.scm/)

This approach rely on chibi scheme wasm build. It use ReactJS. It does support
XHR. But it crash on chrome / chromium. Also it is somewhat big around 5MB.

Here the event loop:

```scheme
(define (create-app init view)
  (let ((model (okvs 'in-memory)))
    (okvs-in-transaction model (lambda (txn) (init txn)))
    (let loop1 ()
      (let ((callbacks (okvs-in-transaction model (lambda (txn) (render! txn)))))
        (wait-on-event!) ;; yields control back to the browser
        (let loop2 ((event (recv-from-javascript))
                    (k #f))
          (cond
           ((and (string=? (car event) "xhr") k)
            (k (cadr event)))
           ((and (string=? (car event) "xhr") (not k))
            (error "Oops! Should not happen"))
           ((string=? (car event) "event")
            (when k
              (pk "User, your wish is my command!..."))
            (call-with-prompt
             (lambda ()
               (let ((new-model (update model callbacks (cadr event))))
                 (set! model new-model)
                 (loop1)))
             (lambda (k obj)
               (send-to-javascript! obj)
               (wait-on-event!)
(loop2 (recv-from-javascript) k))))))))))
```

### LIPS Scheme direct usage of Preact with SXML

LIPS is a JavaScript runtime library that allows using any existing JavaScript library,
you don't need a Scheme library, which adds something because you can use JS libraries directly.
Here is an example using PreactJS (alternative to React) with JSX syntax replaced with SXML.

```scheme
(define Component preact.Component)
(define render preact.render)
(define h preact.h)

(define-class Button1 Component
	(render (lambda (self props state)
			   (sxml (button (@ (onClick (lambda (e)
                                                       (alert "Hello class Component"))))
                                   props.name)))))

(define (Button2 props)
  (sxml (button (@ (onClick (lambda ()
                              (alert "Hello function component"))))
                props.name)))

(render (sxml (div (@ (id "foo"))
                   (p "Hello World")
                   (Button1 (@ (name "me")))
                   (Button2 (@ (name "me")))))
        document.body)
```

SXML is macro created like this:

```scheme
(pragma->sxml h)
```

You can generate a different SXML macro with just `pragma->sxml` macro (e.g. for ReactJS).

Here is the demo in action https://codepen.io/jcubic/pen/JjKbqWd

### using Gambit Scheme JavaScript backend

TODO

## mixed

## others

- Scheme HOP
- ClojureScript om and reframe
