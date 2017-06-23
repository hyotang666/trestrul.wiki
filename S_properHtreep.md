# PROPER-TREEP
## Description:

Tests arg is proper-tree.

```lisp
#?(proper-treep :leaf)
=> NIL
```

```lisp
#?(proper-treep ())
=> T
```

```lisp
#?(proper-treep '(:a :b))
=> T
```

```lisp
#?(proper-treep '(:a . :b))
=> NIL
```

### syntax
(PROPER-TREEP arg)
=> result

## Arguments and Values:

arg := any lisp object

result := boolean

## Affected By:

none

## Side-Effects:

none

## Notes:

## Exceptional-Situations:

