<!-- <title>Read macros</title> -->

KNO provides a limited kind of syntactic extensibility through the use
of *read macros*. Read macros do very little processing at
read/parse-time but generate expressions which can be handled by the
evaluator. All read macros start with the `#` character followed a
sequence of punctuation characters. Some of these read macros are
reserved for KNO itself, like `#(` (vectors) or `#"` (packets). In
this case, any read macro which starts with the reserved form is also
reserved. (So one can't define `#((` as a read macro either).

A read macro sequence terminates with the first non-punctuation character
or on one of the paired start deliimiters `(`, `[`, `"`, or `{`'.

If there isn't a reserved KNO interpretation of the `#` + punct syntax,
the reader creates an expression of the form `(|#*punct*| *arg*)` where *arg*
is the result of reading the expression immediately after the end of the read
macro sequence. If the character at the end is whitespace or a paired end delimiter.

For example, we can define `#^` for uppercasing strings:
````console
(define (|#^| string) (upcase string))
#|kno>| (list #^"alpha" "beta")
("ALPHA" "beta")
````
Since the symbol |#^| is just a variable reference, read macros can expand to functions or macros and can also be implemented and exported from modules.

## Named read macros

The read macro `#:` is reserved for *named* read macros. It has the form: `#:*name*...` where
*name* can contain any characters except for `:` or a paired delimiter (such as open or closed parens).
Like punctuation read macros, named read macros expand into expressions of the form `(#*name* *arg*)`
and the object after the name. If the name ends in an opening delimiter or hash mark, the reader
is called starting at that character; if the name ends in whitespace or a paired closing delimiter,
*arg* defaults to `#default` (meaning no argument), without reading an argument. Otherwise, *arg*
is read starting just after the name, skipping any terminating colon.

For example,
````console
(define (|#reverse| seq) (reverse seq))
#|kno>|# #:reverse:"string"
#|=>|# "gnirts"
#|kno>|# '#:reverse(A B C)
#|=>|# '(C B A)
#|kno>|# #:reverse:#(A B C)
#|=>|# #(C B A)
#|kno>|# #:reverse"string"
#|=>|# "gnirts"
````



