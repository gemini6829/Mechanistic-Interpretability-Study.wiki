[Essence of linear algebra by 3Blue1Brown](https://www.youtube.com/playlist?list=PLZHQObOWTQDPD3MizzM2xVFitgF8hE_ab)

### Linear Combinations, Span, and Basis
* Any coordinates (x, y) are instructions to scale $\hat{i}$ by x and $\hat{j}$ by y. 
* $\hat{i}$ and $\hat{j}$ are the basis vectors of 2D space. Any point can be represented as a linear combination of the basis vectors.
* The span of vectors is the space they can reach.
* If a vector is linearly dependent to other vectors, the span remains unchanged. (If two vectors are linearly independent, their span is a 2D plane.)

### Linear Transformations and Matrices
* Linear transformations can rotate, flip, or stretch space, but they cannot "bend" it. Every transformation can be represented by a matrix.
* The transformation matrix: Column 1: Where the unit X vector ($\hat{i}$) lands. Column 2: Where the unit Y vector ($\hat{j}$) lands.
* When you multiply a vector (input data) by a matrix (weights), you are calculating where that data lands in the new transformed version of space.

### Non-Square Matrices (Dimensions)
* More rows than columns: You are moving to a higher-dimensional space (mapping to more features).
  * 3x2 Matrices (Lifting): This transformation takes a 2D input and "embeds" it into 3D space.
* More columns than rows: You are moving to a lower-dimensional space (compressing features).
  * 2x3 Matrices (Projecting): This squishes 3D space down into 2D. Information is inevitably lost during this "projection."

### Matrix Multiplication as Composition
* Multiplying two matrices ($AB$) is not just a calculation; it is the composition of two transformations. You apply transformation $B$ first, then $A$.
* The order matters ($AB \neq BA$). Rotating then shearing is different from shearing then rotating.

### The Determinant
* The determinant ($\det(A)$) is the scaling factor of area (or volume in 3D) after the transformation. If $\det(A) = 2$, the area of any shape is doubled. If $\det(A) = 0$, the transformation squishes space into a lower dimension (a line or point).
* A negative determinant means the space was "flipped" (orientation reversed)

### Inverse Matrices, Column Space, and Null Space
* The Inverse ($A^{-1}$) is the opposite of the transformation (moving space back to its original state).
* The Column Space is the set of all possible outputs (the span of the columns).
* The Null Space is the set of all vectors that land exactly on the origin after the transformation.

### Dot Products and Duality
* A dot product isn't just a formula; it’s a projection. It measures how much one vector "points" in the direction of another.
* There is a "duality" between a $1 \times n$ matrix (a linear transformation to 1D) and a vector.

### Cross Products and Basis Changes
* The cross product of two vectors returns a third vector that is perpendicular to both and has length equal to the area of the parallelogram formed by the two vectors.
* Change of basis is like translating between different coordinate systems. Different "unit vectors" are used to describe the same points in space.

### Eigenvectors and Eigenvalues
* Most vectors get knocked off their span during a transformation. Eigenvectors are the special ones that stay on their original line—they only get stretched or squished (by a factor called the Eigenvalue).

### Abstract Vector Spaces
* Vector spaces are any object (like functions or polynomials) that obeys the rules of addition and scaling.
* We can treat "text" or "images" as vectors. As long as they follow a few basic axioms, our geometric intuitions about transformations still hold.