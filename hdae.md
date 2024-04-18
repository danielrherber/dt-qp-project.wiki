### Formulation
```math
\begin{align*}
\text{changing :} \quad & u, \mathbf{x} \\
\text{minimize :} \quad & \int_{0}^{1} \left [ x_{1}^2 + x_{2}^2 + 0.005 u^{2} \right ]\mathrm{d}t \\
\text{subject to :} \quad & \dot{\mathbf{x}} = \begin{bmatrix} 0 & 1 \\ 0 & -1 \end{bmatrix} \mathbf{x} + \begin{bmatrix} 0 // 1  \end{bmatrix} u \\
& \mathbf{x}(0) = (0,-1)\\
& \begin{cases}
			   & \text{Examaple 0}\\
            x_{2} - 8(t-0.5)^2 +0.5 \leq 0, & \text{Examaple 1}\\
			x_{1} - 8(t-0.5)^2 +0.5 \leq 0,	& \text{Examaple 2}\\
			x_{1}(0.5) = 0.5	& \text{Examaple 3}
		 \end{cases}
\end{align*}
```