Welcome to the cuda_matrices wiki!


# Future projects:

* using LU decomposition program to make a cuda-accelerated matrix inverter
* cuda-accelerated determinant calculator
* cuda-accelerated image processing/ matrix kernel operations
* eigenvalue/ eigenvector calculator (if it can be parallelized)

# Interesting notes:

* The so-called "Hilbert Matrix" is infamous for its non-singularity for any size n, and is an excellent candidate for testing the numerical stability of any matrix algorithm

## Papers I've investigated:

1. Sadal Anisul Haque, Marc Moreno Maza. _Determinant Computation on the GPU using the Condensation Method_. https://sci-hub.st/10.1088/1742-6596/341/1/012031
2. Jack Dongarra et al. _High-performance Cholesky factorization for GPU-only execution_. https://www.icl.utk.edu/files/publications/2017/icl-utk-987-2017.pdf