# DOTREE
## Description:

iterate body with var bound by each leaf of TREE.

```lisp
#?(dotree(l '(1 2 . 3))
    (princ l))
:outputs "123"
```

### syntax
(DOTREE (var tree &optional return) &body body)
=> result

## Arguments and Values:

var := symbol which bound by each leaf. otherwise error.

```lisp
#?(dotree(0 '(1 2 . 3))
    (princ 0))
:signals error
```

tree := tree generate form. Not evaluated.

When the form does not generate tree structured list,

an error is signaled.

```lisp
#?(dotree(l 'tree)
    (princ l))
:signals invalid-tree
,:ignore-signals warning
```

return := return form which evaluated only once after iteration.

```lisp
#?(dotree(l '(1 2 . 3) :result)
    (princ l))
=> :RESULT
,:stream NIL
```

body := implicit progn

result := return value of RETURN. The default is nil.

```lisp
#?(dotree(l '(1 2 . 3))
    (1+ l))
=> NIL
```

## Affected By:

none

## Side-Effects:

none

## Notes:

can declare about VAR at top of BODY.

```lisp
#?(dotree(l '(1 2 . 3))
    (declare(type fixnum l))
    (princ l))
:outputs "123"
```

VAR is able to see from RETURN form,

but VAR is bound NIL in such time.

```lisp
#?(dotree(l '(1 2 . 3)(princ l))
    (1+ l))
:outputs "NIL"
```

BLOCK named NIL is implicitly established.

So RETURN is able to be used.

```lisp
#?(dotree(l '(1 2 3 4))
    (if(= 3 l)
      (return)
      (princ l)))
:outputs "12"
```

When empty tree comes, only return form is evaluated.

```lisp
#?(dotree(l () :hoge)
    (princ l))
=> :hoge
```

When CL:RETURN is called, RETURN form is not evaluated.

```lisp
#?(dotree(l '(1 2 3 4)(princ l))
    (if(= l 3)
      (return)
      (princ l)))
:outputs "12"
```

TAGBODY is implicitly established.

So GO is able to be used in body.

```lisp
#?(dotree(l '(1 2 3 4))
    (if(= 3 l)
      (go 3)
      (go :end))
    3
    (princ l)
    :end
    (princ l))
:outputs "12334"
```

## Exceptional-Situations:

