This article is for people who are currently using LWJGL 2 and wanting to switch to LWJGL 3.
So if you are using LWJGL 2 and especially its "util" jar with the classes in the included _vector_ package, you can migrate easily to JOML.

Vector and Matrix operations
----------------------------

JOML uses a very similar design compared to LWJGL 2's util vecmath classes. All operations on vectors and matrices come in the two known fashions:
- as instance methods operating on the object itself and changing its value
- as static methods accepting the source object and the destination object which will hold the result

The methods _rotate()_, _translate()_ and _scale()_ also do post-multiplication of their respective transformations with the current matrix values.

One important difference is the handling of NIO FloatBuffers when getting values from or writing values into a FloatBuffer. In LWJGL 2 the position of the FloatBuffer will be incremented by load and store operations.
In JOML the position _will not_ be changed!

Some Matrix4f operations have different names or do not exist (currently) in JOML, though, and these are listed in the following table:

| LWJGL 2         | JOML              | Alternative in JOML  |
| --------------- |-------------------|----------------------|
| setIdentity     | identity          |                      |
| setZero         | zero              |                      |
| load            | set               |                      |
| store           | get               |                      |
| determinant3x3  | determinant3x3    |                      |
| loadTransposed  | N/A               |M.set(), M.transpose()|
| storeTransposed | N/A               |M.get(TM),TM.transpose(),TM.get()|
| store3f         | N/A               |                      |


The same table for vector operations in Vector4f:

| LWJGL 2         | JOML              | Alternative in JOML  |
| --------------- |-------------------|----------------------|
| translate       | add               |                      |
| normalise       | normalize         |                      |
| load            | N/A               | 4 x FloatBuffer.get  |
| scale           | mul               |                      |
| store           | N/A               | 4 x FloatBuffer.put  |

GLU operations
--------------

The matrix operations implemented in the GLU class are part of the Matrix4f in JOML.
However, unlike the methods in LWJGL 2, JOML does not interface with OpenGL to multiply the matrices.
Instead, JOML post-multiplies the projection and view transformations by the Matrix4f they are invoked on.
So, they work just like the other transformation methods rotate(), scale() and translate() in JOML.

Therefore, you need to fill a FloatBuffer and use glLoadMatrixf() if you want to upload the matrix to OpenGL:
```Java
Matrix4f m = new Matrix4f();
m.perspective((float) Math.toRadians(45), (float)width/height, 0.1f, 100.0f);
FloatBuffer fb = BufferUtils.createFloatBuffer(16);
m.get(fb);
glMatrixMode(GL_PROJECTION);
glLoadMatrixf(fb);
```

The following table contains the differences between LWJGL 2's GLU class and JOML's Matrix4f class:

| LWJGL 2         | JOML              | Differences                               |
| --------------- |-------------------|-------------------------------------------|
| gluPerspective  | perspective       | In JOML the fov angle is given in radians |
| gluLookAt       | lookAt            |                                           |
| gluProject      | project           |                                           |
| gluUnProject    | unproject         |                                           |
| gluOrtho2D      | ortho2D           |                                           |
| gluPickMatrix   | N/A               |                                           |

The methods _project()_ and _unproject()_ come in two versions:
- as instance method for un/projecting from the Matrix4f on which the method is invoked, which is expected to contain the projection matrix (including any view or model transformations)
- a static method for un/projecting from two given _proj_ and _view_ matrices. These latter arguments are effectively the swapped _modelMatrix_ and _projMatrix_ parameters from LWJGL 2's _GLU.gluUnproject()_, to better reflect the interface of the native GLU function

To stay allocation-free and perform the necessary matrix inversion without altering any original source matrix, _unproject()_ takes an additional Matrix4f parameter, which will hold the inverse of the input matrices when the method returns.