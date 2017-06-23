# TREEP
## Description:

Tests arg is tree.

```lisp
#?(treep :leaf)
=> NIL
```

```lisp
#?(treep ())
=> T
```

```lisp
#?(treep '(:a :b))
=> T
```

```lisp
#?(treep '(:a . :b))
=> T
```

### syntax
(TREEP arg)
=> result

## Arguments and Values:

arg := any lisp object.

result := boolean

## Affected By:

none

## Side-Effects:

none

## Notes:

## Exceptional-Situations:

