# ASUBST-IF
## Description:

substitute leaf which satisfies PREDICATE.

```lisp
#?(asubst-if #'princ-to-string
	     (lambda(x)
	       (unless (listp x)
		 (evenp x)))
	     '(1 2 3 4 5))
=> (1 "2" 3 "4" 5)
,:test equal
```

### syntax
(ASUBST-IF substituter predicate tree &key (key #'identity))
=> result

## Arguments and Values:

substituter := function designator which designates the function which accepts one argument.

if it is not function designator, an error is signaled.

```lisp
#?(asubst-if :not-function-designator
	     (lambda(x)
	       (unless(listp x)
		 (numberp x)))
	     '(1 2 3 4 5))
:signals (or undefined-function
	     error ; for ccl
	     )
```

predicate := function designator which desigates the function which accepts one argument.

if it is not funciton designator, an error is signaled.

```lisp
#?(asubst-if #'identity :not-function-designator '(1 2 3))
:signals (or undefined-function
	     error ; for ccl
	     )
```

tree := leaf or tree structured list.

```lisp
#?(asubst-if #'symbol-name #'symbolp :hoge)
=> "HOGE"
,:test string=
```

key := function designator which designates the function which accepts one argument.

if it is not function designator, an error is signaled.

```lisp
#?(asubst-if 'string (complement #'symbol-package)
	     '(hoge :hoge #:hoge "HOGE")
	     :key #'(lambda(x)
		      (and (symbolp x)
			   x)))
=> (hoge :hoge "HOGE" "HOGE")
,:test equal
```

```lisp
#?(asubst-if #'string #'null '(hoge :hoge #:hoge nil)
	     :key :not-function-designator)
:signals undefined-function
```

result := substituted leaf or tree.

## Affected By:

none

## Side-Effects:

none

## Notes:

Top level node (i.e. root) is also tested.

```lisp
#?(asubst-if (constantly :hoge) #'listp '(:a :b :c))
=> :hoge
```

## Exceptional-Situations:

