
## System of equations

System of $n$ equations in $n$ unknowns

$$
F(x): R^n \to R^n
$$

Find an $n \times 1$ vector $x^\star$ such that

$$
F(x^\star) = 0
$$


## Possibly underdetermined systems

* Singularity (reduced rank) may occur in the Jacobian matrix at any $x$ where $F$ is differentiable

$$
\mathrm{rank}\ {J(x)} \le n 
$$

$$
J(x) \equiv \left[ \frac{\partial f}{\partial\ x_1},\ \dots,\ \frac{\partial f}{\partial\ x_n} \right]
$$


* A singularity, $\mathrm{rank}\ J < n$,  means infinitely many solutions (one or more free variables)

* If the system is underdetermined, the goal is either to return one arbitrary solution or to fix some or all free variables at particular values (see [[Fixing free variables|characteristics-of-the-systems-to-be-solved#fixing-free-variables]])

## Sparse system

A large number of the Jacobian elements are identically zero

$$
\mathrm{nnz}\ J \ll n^2
$$

where $\mathrm{nnz}$ is the number of identically nonzero elements (independent of $x$).

## Fixing free variables

Whenever $\mathrm{rank}\ J = m < n$, the implementation of the algorithm should be able to solve the following system:

1. Split the vector $x$ into an $(n-k)\times 1$ subvector $x'$ of unknowns and a $k\times 1$ subvector $x''$ of fixed values, where $k \in \\{ 1, \dots, n-m \\}$

2. It is assumed as granted that the the vector $x$ is split into $x'$ and $x''$ so that the rank of the Jacobian of the new system, $J'$, is the same as the rank of the original Jacobian, evaluated at any point where differentiable (this is to make sure that $x''$ are truly free variables...)

$$
\mathrm{rank}\ J = \mathrm{rank}\ J' = m
$$


3. Solve the same system of equations for a reduced number of unknowns, $x'$, taking $x''$ as fixed parameters

$$
F'(x') \equiv F(\left. x \mid x''=\bar x'' \right.): R^{n-k} \to R^n
$$


