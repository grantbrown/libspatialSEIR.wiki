1. Move applicable OpenCL code to vector data types
    - Few devices have hardware support for double precision vectors. 
    - Perhaps explore whether floating point data types could be optionally used. This would undoubtedly be faster (especially with vector data types), but might have accuracy/overflow problems. As long as we guard against overflow, MCMC methods ought to be fairly robust to floating point precision...
2. Implement basic reproductive number estimation.
    - Partially complete. Next generation matrix works, but currently pass to R for eigen analysis. Time to add some LAPACK, or get really familiar with level 3 BLAS. 
3. Consider trimming down the embedded version of clBLAS
4. Figure out a robust way to "install" to the build directory, make R link to libraries there rather than installing to /usr/local/whatever 
    - Become CMake wizard
    - Consider trying to write a script which creates a more distributable R package. 
5. More doxygen
6. Clean up Rcpp API. Specifically, factor out the following components:
    - Exposure Model. 
    - Reinfection Model.
    - Sampling Behavior
        - use #define statements to standardize libspatialSEIR options.
7. Standardize the runSimulation functions given in the scripts, add to the R package. 
8. We really need a better set of generateProposal functions. Perhaps MLE based?
9. Finish re-implementing the simulation functions to use the new "model" object.
10. Implement additional data models, create applicable API.
11. Extend OpenCL mode to multiple sampling algorithms. 
