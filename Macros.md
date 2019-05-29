# Macros

FramerD's Dirty Macros
  
FramerD provides a very simple macro facility for implementing syntactic
extensions of the core FramerD language. When the value of a symbol is a list
of the form:

    
    
    (macro (expr) body...)
    

the evaluator uses body to preprocess all expressions starting with the
symbol. The expressions in body are evaluated in a "safe environment" where
only the basic Scheme/FramerD functions are available and the variable expr
is bound to the top level expression being processed. For example:

    
    
    (define push
     '(macro (expr)
       `(set! ,(caddr expr) (cons ,(cadr expr) ,(caddr expr)))))
    

defines a version of Common LISP's `push` macro, used thus:

    
    
    #|fdconsole>|# (define atoms '())
    #|fdconsole>|# (push 'x atoms)
    #|fdconsole>|# (push 'y atoms)
    #|fdconsole>|# atoms
    (Y X)
    #|fdconsole>|# (let ((nums '()))
                 (dotimes (i 5) (push i nums))
                 nums)
    (5 4 3 2 1)
    

