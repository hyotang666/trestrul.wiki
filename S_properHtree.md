# PROPER-TREE
## Description:

Tree structured list but without dotted pair.

```lisp
#?(typep () 'proper-tree)
=> T
```

```lisp
#?(typep '(:a . :b) 'proper-tree)
=> NIL
```

```lisp
#?(typep '(:a :b) 'proper-tree)
=> T
```

```lisp
#?(typep :atom 'proper-tree)
=> NIL
```

```lisp
#?(typep '((:a :b)) 'proper-tree)
=> T
```

```lisp
#?(typep '((:a . :b) :c) 'proper-tree)
=> NIL
```

## Compound Type Specifier Kind:

none

## Compound Type Specifier Syntax:

## Compound Type Specifier Arguments:

## Compound Type Specifier Description:

