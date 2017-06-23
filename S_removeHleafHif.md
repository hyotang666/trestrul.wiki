# REMOVE-LEAF-IF
## Description:

Remove leaf which satisfies FUNCTION.

```lisp
#?(remove-leaf-if #'evenp '(1 (2 3) 4))
=> (1 (3))
,:test tree-equal
```

### syntax
(REMOVE-LEAF-IF function tree &key (key #'identity) (keep t))
=> result

## Arguments and Values:

function := function-designator which designates the function which accepts one argument.

Otherwise error.

```lisp
#?(remove-leaf-if 'oddp '(1 (2 3) 4))
=> ((2)4)
,:test tree-equal
```

```lisp
#?(remove-leaf-if :not-function-designator '(1 (2 3) 4))
:signals undefined-function
```

tree := tree structured list, otherwise error.

```lisp
#?(remove-leaf-if #'evenp 0)
:signals invalid-tree
```

key := function-desinator which designates the function which accepts one argument.

```lisp
#?(remove-if #'evenp '("1" "2" "3"))
:signals type-error
```

```lisp
#?(remove-if #'evenp '("1" "2" "3") :key #'parse-integer)
=> ("1" "3")
,:test equal
```

keep := boolean which control whether keep empty node or not.

The default is T.

```lisp
#?(remove-leaf-if #'evenp '(1 (2) 3))
=> (1 () 3)
,:test tree-equal
```

```lisp
#?(remove-leaf-if #'evenp '(1 (2) 3) :keep nil)
=> (1 3)
,:test tree-equal
```

result := newly consed tree structured list.

```lisp
#?(let((tree '(1 2 3)))
    (eq tree (remove-leaf-if #'evenp tree)))
=> NIL
```

## Affected By:

none

## Side-Effects:

none

## Notes:

## Exceptional-Situations:

