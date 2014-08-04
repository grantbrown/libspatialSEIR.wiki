1. Figure out a robust way to "install" to the build directory, make R link to libraries there rather than installing to /usr/local/whatever 
    - Become CMake wizard
    - Working on compiling standalone R package, currently trying to wrap Rcpp::Rcout in a template to allow libspatialSEIR to build with and without R/Rcpp. Also should probably bundle an Eigen subrepository to simplify install process. 
2. Implement basic reproductive number estimation.
    - Partially complete. Next generation matrix works, but currently pass to R for eigen analysis. Time to add some LAPACK, or get really familiar with level 3 BLAS. 
3. Consider trimming down the embedded version of clBLAS
4. More doxygen
5. Standardize the runSimulation functions given in the scripts, add to the R package. 
6. We really need a better set of generateProposal functions. Perhaps MLE based?
7. Implement additional data models, create applicable API.
8. Extend OpenCL mode to multiple sampling algorithms. 
9. Finish writing decorrelation sampler classes
10. Clean up R level API
