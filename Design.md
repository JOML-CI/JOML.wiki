This article explains the design decisions behind JOML.

Vector arithmetics
------------------
Vector arithmetics comprises of all operations that work on vectors.
This includes all operations taking vectors as parameters/operands.

When working with vectors, we would really like to do this:
```Java
v = (1, 2, 3);
w = (2, 3, 4);
z = v + w * 2;
```
However, this is not valid Java syntax for three reasons:
- the use of implicit types
- the use of the illegal parentheses as vector constructor
- the use of the non-overloaded + and * operators that only work on primitives

Because Java does not have operator overloading, JOML needs to find a way to make vector arithmetic
as painless as possible in Java.
The natural way to do this is to think about operators as functions with an infix notation.
If we abandon the infix notation (and use prefix notation instead) and also give the symbols
valid Java method names, we can make operators work like this:

```Java
v = (1, 2, 3);
w = (2, 3, 4);
z = v.add(w.mul(2));
```

This solves the last of the above problems but keeps the first two.
We must now find a way to construct vectors in Java. And what would be more reasonable than using a Java *constructor*. :)
With constructors we have to name our vector types. JOML chooses Vector4f to mean a vector comprising four single-precision floating point values:

```Java
Vector4f v = new Vector4f(1, 2, 3);
Vector4f w = new Vector4f(2, 3, 4);
Vector4f z = v.add(w.mul(2));
```

The above is now valid Java, and in fact it would work this way in JOML.
But in Java there is no such thing as "value types."
This means that your vectors are objects in Java memory that have identity.
Therefore, we must now define the *semantics* of each vector operation, specifying exactly what arguments that operation take and 
what exactly the return value is, in terms of Java object identities.

