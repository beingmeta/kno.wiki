Kno is designed to support robust performant multi-threaded libraries, services, and applications. This support starts with the fine-grained locking and lockless GC of the Kno runtime. It extends into Kno's server/servlet architecture, where asynchronous I/O keeps worker/content threads from blocking on network I/O. It is realized in the Kno language through both high-level constructs for using multiple threads and CPUs and lower level functions for implement new high-level constructs.

The threading implementation introduces three kinds of objects:
* threads are objects representing operating system (POSIX) threads;
* synchronized lambdas are procedures which can only be applied in one thread at any one time;
* synchronizers are a combination of mutexes, R/W locks, and conditional variables.

The simplest high level construct for using multiple threads is `PARALLEL` which is a version of the `CHOICE` function which evaluates each of its arguments in a separate thread. For example,
````console
(define (tree-find x tree)
  (cond ((equal? x tree) x)
        ((pair? tree) (choice (tree-find x (cdr tree)) (tree-find x (cdr tree))))
        (else (fail))))
#|kno>|# (parallel (tree-find 'foo (car x)) (tree-find 'bar (cdr x)))
````

Another high level construct is the `SPAWN` function, which is a version of `EVAL` which creates a new thread to evaluate an expression, returning that thread. For example,
````console
#|kno>|# (def finder (spawn (tree-find 'foo tree))
````
