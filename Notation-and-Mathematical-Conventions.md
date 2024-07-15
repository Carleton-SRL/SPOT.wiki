## Notation

* _Scalars_ are denoted by lowercase symbols, $a$. 
* _Vectors_ are denoted by a symbol with an overhead arrow, $\vec{a}$. 
* _Matrices_ are denoted by bold symbols, $\mathbf{A}$.
* _Reference frames_ are denoted by a cursive F with a subscript to differentiate between reference frames, $\mathcal{F}_a$. A reference frame $\mathcal{F}_a$ is defined by its unit vectors $\\{ \vec{a}_x, \vec{a}_y, \vec{a}_z \\}$. 
* A _vectrix_ defines a matrix of the unit vectors of a reference frame and is denoted by the reference frame symbol with an overhead arrow, i.e., $\vec{\mathcal{F}}_a^\top = \[ \vec{a}_x \ \  \vec{a}_y  \ \ \vec{a}_z \] $.

## Vector Convention

Any vector can be expressed as a linear combination of its components in a given reference frame. For example, the vector $\vec{u}$ can be expressed in $\mathcal{F}_a$ through its three-dimensional components in this specific reference frame 

$$\mathbf{u}_a = \begin{bmatrix} u_{x,a} \\  u_{y,a} \\ u_{z,a} \end{bmatrix} $$

 as  $\mathbf{u}_a$



$$\vec{u} = \[ \vec{a}_x  \vec{a}_y   \vec{a}_z \]  $$


## Matrix Convention

For some matrix $\mathbf{A} \in \mathbb{R}^{n \times m}$, which can be written as

$$ \mathbf{A} = [A_{ij}] = \begin{bmatrix} A_{11} & A_{12} & \dots & A_{1m} \\ 
                                A_{21} & A_{22} & \dots & A_{2m} \\
                                \vdots & \vdots & \ddots & \vdots \\
                                A_{n1} & A_{n2} & \dots & A_{nm} \\
 \end{bmatrix} $$

then $A_{ij}$ denotes the $i$,$j$th element of the matrix $\mathbf{A}$.

## Standard Variable Definitions

