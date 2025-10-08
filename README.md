# Gradient and Newton's Method for Optimization

This project implements a hybrid optimization method that combines the gradient descent method with Newton's method, using Cholesky decomposition to solve linear systems. The implementation is done in Python.

## Features

- **Hybrid Gradient-Newton Method**: Uses Newton's method when the Hessian is positive definite and gradient descent otherwise.
- **Backtracking Line Search**: Implements line search with backtracking to ensure convergence.

## Code Structure

### Main Class: `GradientNewton`

- **`__init__`**: Configures parameters such as Armijo constant (`c`), reduction factor (`rho`), tolerance (`epsilon`), and maximum iterations.
- **`fchol`**: Performs Cholesky decomposition to check positive definiteness of the Hessian.
- **`trian`**: Solves triangular systems.
- **`backtracking`**: Implements line search with Armijo condition.
- **`optimize`**: Executes the hybrid optimization algorithm.

### Test Functions

1. **`f1`**: Rosenbrock function - Minimum at `(1, 1)`
2. **`f2`**: Exponential function - Minimum at `(-1/√2, 0)`
3. **`f3`**: Nonlinear system - Minimum at `(5, 4)`

## Usage

```python
# Initialize optimizer
optimizer = GradientNewton(c=0.5, rho=0.5, epsilon=1e-5)

# Run optimization
results = optimizer.optimize(x0, grad_hess_function, objective_function, x_opt)