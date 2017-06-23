# REMOVE-LEAF
## Description:

remove specified LEAF from TREE.

```lisp
#?(remove-leaf 4 '(1 2 3 (4)))
=> (1 2 3 ())
,:test tree-equal
```

### syntax
(REMOVE-LEAF item tree &key (test #'eql) (key #'identity) (keep t))
=> result

## Arguments and Values:

item := non NIL atom, otherwise unspecified.

```lisp
#?(remove-leaf () '(()1 2))
=> unspecified
```

tree := tree structured list, otherwise error.

```lisp
#?(remove-leaf 1 1)
:signals invalid-tree
```

test := function-designator which designate the function which accepts two arguments.

Otherwise error.

The default is CL:EQL.

```lisp
#?(remove-leaf (princ-to-string 1) (list "2" "1" "0"))
=> ("2" "1" "0")
,:test equal
```

```lisp
#?(remove-leaf "1" '("2" "1" "0") :test 'string=)
=> ("2" "0")
,:test equal
```

```lisp
#?(remove-leaf "1" '("2" "1" "0") :test :not-function-designator)
:signals undefined-function
```

key := function-designator which designates the function which accepts one argument.

Otherwise error.

The default is CL:IDENTITY.

```lisp
#?(remove-leaf 1 '("2" "1" "0"))
=> ("2" "1" "0")
,:test equal
```

```lisp
#?(remove-leaf 1 '("2" "1" "0"):key #'parse-integer)
=> ("2" "0")
,:test equal
```

```lisp
#?(remove-leaf "1" '("2" "1" "0") :key :not-function-designator)
:signals undefined-function
```

keep := boolean

control flag, whether keep empty node (i.e. NIL) or not.

The default it T.

```lisp
#?(remove-leaf 1 '(1 2 (1) 2))
=> (2 () 2)
,:test tree-equal
```

```lisp
#?(remove-leaf 1 '(1 2 (1) 2) :keep nil)
=> (2 2)
,:test tree-equal
```

result := newly consed tree structured list.

```lisp
#?(let((tree '(1 2 3 4 5)))
    (eq tree (remove-leaf 0 tree)))
=> NIL
```

## Affected By:

none

## Side-Effects:

none

## Notes:

TREE must be proper tree. See PROPER-TREE for detail.

## Exceptional-Situations:

