## [Essence of linear algebra by 3Blue1Brown](https://www.youtube.com/playlist?list=PLZHQObOWTQDPD3MizzM2xVFitgF8hE_ab)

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

## [MIT 18.06 Linear Algebra](https://web.mit.edu/18.06/www/)

1. The Core Foundation (High Priority)
These lectures build the mental model of "Weights as Linear Maps" and "Activations as Vectors."

Lecture #6: Column Space and Nullspace – Essential for understanding which "directions" in a model's activation space actually contain information.

Lecture #9: Independence, Basis, and Dimension – Critical for the Linear Representation Hypothesis, which suggests models represent concepts as directions in space.

Lecture #10: The Four Fundamental Subspaces – This provides the "Big Picture" of how data moves through a matrix (layer).

2. Geometry and Projections (Essential for "Circuit" Analysis)
In MI, you often want to "probe" a model by projecting activations onto specific directions to see if a concept (like "sentiment" or "syntax") is present.

Lecture #14: Orthogonal Vectors and Subspaces – Basics of how different features can be independent of one another.

Lecture #15 & #16: Projections onto Subspaces & Least Squares – These are the mathematical foundations for Linear Probing and understanding how a model "filters" information through its heads and layers.

3. Advanced Tools (The "MI Researcher's Toolkit")
These topics are where the "mechanistic" part of the research happens.

Lecture #21 & #22: Eigenvalues, Eigenvectors, and Diagonalization – Necessary for understanding model stability and how certain "circuits" or repeating patterns emerge during training.

Lecture #29: Singular Value Decomposition (SVD) – If you only watch one advanced lecture, make it this one. SVD is used constantly in MI to compress models, identify "important" directions of data, and perform "weight-based" interpretability.

Lecture #31: Change of Basis – Critical for understanding Superposition. Models often store more features than they have dimensions by using "non-standard" bases.

Lecture #33: Left and Right Inverses; Pseudoinverse – Useful for "reversing" a layer's operation to see what input would have caused a specific internal activation.