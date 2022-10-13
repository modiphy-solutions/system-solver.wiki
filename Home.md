
# Characteristics of the systems to be solved

System of $n$ equations in $n$ unknowns

$$
F(x): R^n \to R^n
$$

Find an $n \times 1$ vector $x^\star$ such that

$$
F(x^\star) = 0
$$


## Possibly underdetermined system

* Singularity (reduced rank) in the Jacobian matrix at any $x$ where $F$ is differentiable

$$
\mathrm{rank}\ {J(x)} \le n 
$$

where

$$
J(x) \equiv \left[ \frac{\partial f}{\partial\ x_1},\ \dots,\ \frac{\partial f}{\partial\ x_n} \right]
$$


* Implies infinitely many solutions (one or more free variables)

* The goal is either to return one arbitrary solution  or to fix some or all free varibles at particular values, and solve (effectively) an exactly detetermined system (see [[Fixing|characteristics-of-the-systems-to-be-solved#fixing-free-variables]]

## Sparse system

$$
\mathrm{nnz}\ J \ll n^2
$$

where $\mathrm{nnz}$ is the number of identically nonzero elements (independent of $x$).

## Fixing free variables

Whenever $\mathrm{rank} = m < n$, the implementation of the algorithm should be able to solve the following system:

1. Split the vector $x$ into an $(n-k)\times 1$ subvector $x^\dagger$ of unknowns and a $k\times 1$ subvector $x^\ddagger$ of fixed values, where $k \in \\{ 1, \dots, m \\}$

2. Solve the same system of equations for a reduced number of unknowns, $x^\dagger$, taking $x^\ddagger$ as fixed parameters

$$
F^\dagger(x^\dagger): R^{n-k} \to R^n
$$



