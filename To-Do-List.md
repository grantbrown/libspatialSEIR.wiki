1. Figure out a robust way to "install" to the build directory, make R link to libraries there rather than installing to /usr/local/whatever 
    - This works now, so time to focus on making the CMakeLists.txt file able to deal with windows builds using the usual R toolset.
2. Implement basic reproductive number estimation.
    - Partially complete. Add some eigen magic. 
3. Consider trimming down the embedded version of clBLAS
4. More doxygen
5. Standardize the runSimulation functions given in the scripts, add to the R package. 
6. We really need a better set of generateProposal functions. Perhaps MLE based?
7. Implement additional data models, create applicable API.
8. Extend OpenCL mode to multiple sampling algorithms. 
9. Clean up R level API
