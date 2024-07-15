## Notation

* _Scalars_ are denoted by lowercase symbols, $a$. 
* _Vectors_ are denoted by a symbol with an overhead arrow, $\vec{a}$. 
* _Matrices_ are denoted by bold symbols, $\mathbf{A}$.
* _Reference frames_ are denoted by a cursive F (generated using \mathcal{} command) with a subscript to differentiate between reference frames, $\mathcal{F}_a$. 
* A reference frame $\mathcal{F}_a$ is defined by its _unit vectors_ $\\{ \vec{a}_x, \vec{a}_y, \vec{a}_z \\}$. 
* A _vectrix_ defines a matrix of the unit vectors of a reference frame and is denoted by the reference frame symbol with an overhead arrow, i.e., $\vec{\mathcal{F}}_a^\top = \[ \vec{a}_x \ \  \vec{a}_y  \ \ \vec{a}_z \] $.

## Standard Nomenclature

A standard nomenclature to be used across all lab publications is found below.

_Inertial and relative states of each platform_:
* Chaser inertial position: $\mathbf{x}_c = \[ x_c  \ \ \ y_c \ \ \ \theta_c \]^\top $
* Target inertial position:  $\mathbf{x}_t = \[ x_t  \ \ \ y_t \ \ \ \theta_t \]^\top $
* Obstacle inertial position:  $\mathbf{x}_o = \[ x_o  \ \ \ y_o \ \ \ \theta_o \]^\top $
* Chaser pose relative to target: $\mathbf{r}_{ct} = \mathbf{x}_c - \mathbf{x}_t $
* Chaser pose relative to obstacle: $\mathbf{r}_{co} = \mathbf{x}_c - \mathbf{x}_o $

_Reference Frames_ (using \mathcal{} command):
* Inertial reference frame: $\mathcal{F}_I$
* Body-fixed reference frame (general): $\mathcal{F}_B$
   * For each specific platform, the superscript specifies the platform. 
   * The chaser platform has body-fixed reference frame $\mathcal{F}_B^C$
   * The target platform has body-fixed reference frame $\mathcal{F}_B^T$
   * The obstacle platform has body-fixed reference frame $\mathcal{F}_B^O$

_Reference Frame Unit Vectors_ (using \mathcal{} command):
* Inertial reference frame unit vectors: $\vec{\mathcal{I}}_x$, $\vec{\mathcal{I}}_y$
* Body-fixed reference frame unit vectors (general): $\vec{\mathcal{B}}_x$, $\vec{\mathcal{B}}_y$
   * For each specific platform, the superscript specifies the platform. 
   * The chaser platform has body-fixed reference frame unit vectors $\vec{\mathcal{B}}_x^C$, $\vec{\mathcal{B}}_y^C$
   * The target platform has body-fixed reference frame unit vectors $\vec{\mathcal{B}}_x^T$, $\vec{\mathcal{B}}_y^T$
   * The obstacle platform has body-fixed reference frame unit vectors $\vec{\mathcal{B}}_x^O$, $\vec{\mathcal{B}}_y^O$
  <!-- * For each specific platform, the preceding subscript specifies the platform. For example, the chaser platform has a body-fixed reference frame unit vector $\vec{B}_{c,x}$ -->
