# Mixed-Precision Sparse Matrix Solver for CFD

🚧 **Status: Under Active Development / Refactoring** 🚧
*Notice: This repository is currently being optimized and refactored for upcoming placement reviews. Full source code, profiling charts, and validation metrics will be pushed shortly.*

### 🎯 Objective
To optimize the pressure-Poisson equation—the primary computational bottleneck in incompressible CFD codes.

### ⚙️ Methodology & Approach
Constructing a 2D Laplacian matrix using cupyx.scipy.sparse and implementing a custom Conjugate Gradient (CG) loop that calculates residuals in float32 but updates the solution in float64.

### 🚀 Expected Results & Validation
A drastic reduction in VRAM consumption and convergence time while strictly maintaining the mathematical integrity of the pressure field.

---
**Note on Attribution:** *This project utilizes the CuPy framework. Custom sparse matrix implementations are being tailored specifically for finite-difference stencils.*