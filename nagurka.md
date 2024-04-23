## nagurka

### Formulation
```math
\begin{align*}
\text{changing :} \quad & u,x_1,x_2 \\
\text{minimize :} \quad & \int_{34/15}^{4}\left[ x_1^2 + 10^{-3} u^2 \right] \mathrm{d}t \\
\text{subject to :} \quad & \dot{\mathbf{x}} = \begin{bmatrix}x_2 \\ u \end{bmatrix} \\
& x_1(34/15) = 302399/50625 \\
& x_2(34/15) = 70304/3375 \\
& -x_1(t) + 15 - (t-4)^4 \leq 0
\end{align*}
```

### Reference
Section 6.4 of R. Luus, *Iterative Dynamic Programming*. CRC Press, 2000, isbn: 1584881488


### Solution
There is currently no exact solution.