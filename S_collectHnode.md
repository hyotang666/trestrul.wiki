# COLLECT-NODE
## Description:

collect node from TREE.

```lisp
#?(collect-node :export `(defpackage :hoge (:use :cl)
			       (:export :a :b :c)
			       (:export :d :e :f))
		:key #'car)
=> ((:export :a :b :c)(:export :d :e :f))
,:test equal
```

### syntax
(COLLECT-NODE target tree &key (key #'identity) (test #'eql) recursive-p)
=> result

## Arguments and Values:

target := T

tree := tree structured list. Otherwise error.

```lisp
#?(collect-node :hoge :not-tree)
:signals invalid-tree
```

key := function designator which designates the function which accepts one node as argument.

The default is CL:IDENTITY.

If it is not function designator, an error is signaled.

```lisp
#?(collect-node :use '((:use :cl)(:export :a :b :c))
		:key :not-function-designator)
:signals undefined-function
```

test := function designator which designates the function which accepts two arguments.

The default is CL:EQL.

if it is not function-designator, an error is signaled.

```lisp
#?(collect-node '(:use :cl) '((:use :cl)(:export :a :b :c))
		:test :not-function-designator)
:signals undefined-function
```

recursive-p := boolean which control whether call collect-node recursively or not.

```lisp
#?(collect-node :tag '((:tag recursively (:tag)))
		:key #'car)
=> ((:tag recursively (:tag)))
,:test equal
```

```lisp
#?(collect-node :tag '((:tag recursively (:tag second)))
		:key #'car
		:recursive-p T)
=> ((:tag recursively (:tag second))
    (:tag second))
,:test equal
```

result := list which may contains node.

## Affected By:

none

## Side-Effects:

none

## Notes:

When both :key and :test are not specified,

return form is always nil unless target is nil.

```lisp
#?(collect-node :tag '((:tag 1 (:tag 2))))
=> NIL
```

```lisp
#?(collect-node nil '((:tag 1 ()(:tag 2 ()))))
=> (NIL NIL NIL NIL NIL)
```

#### i.e. ((:tag 1 NIL (:tag 2 NIL . NIL) . NIL) . NIL)

Works fine even if :recirsive-p T is specified (i.e. never infinite loop).

```lisp
#?(collect-node nil '((:tag 1 NIL(:tag 2 NIL)))
		:recursive-p T)
=> (NIL NIL NIL NIL NIL)
,:test equal
```

```lisp
#?(collect-node nil '())
=> (NIL)
```

remember tree is one kind of node.

```lisp
#?(collect-node nil '() :recursive-p t)
=> (NIL)
,:test equal
```

```lisp
#?(collect-node nil '(NIL))
=> (NIL NIL)
```

remember (NIL) is (NIL . NIL)

```lisp
#?(collect-node nil '(NIL) :recursive-p t)
=> (NIL NIL)
,:test equal
```

## Exceptional-Situations:

