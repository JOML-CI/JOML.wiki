This article explains the design decisions behind JOML.

Vector arithmetics
------------------
Vector arithmetics comprises of all operations that work on vectors. This includes all operations taking vectors as parameters/operands.
Usually, we would like to do this:
```Java
v = (1, 2, 3);
w = (2, 3, 4);
z = v + w * 2;
```
This is not valid Java syntax for two reasons:
- the use of implicit types
- the use of the illegal parentheses as vector constructors
- the use of the non-overloaded + and * operators that only work on primitives and String

Because Java does not have operator overloading, JOML needs to find a way to make vector arithmetic as painless as possible in Java.
The natural way to do this is to think about operators as functions with an infix notation.
If we abandon the infix notation and also give the symbols valid method identifier names,
we can make operators work like this:

```Java
v = (1, 2, 3);
w = (2, 3, 4);
z = v.add(w.mul(2));
```

This solves the last of the above problem but keeps the first two.
We must use the 