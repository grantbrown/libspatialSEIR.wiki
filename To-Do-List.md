1. Figure out a robust way to "install" to the build directory, make R link to libraries there rather than installing to /usr/local/whatever 
    - This works now, so time to focus on making the CMakeLists.txt file able to deal with windows builds using the usual R toolset.
2. Consider trimming down the embedded version of clBLAS
3. More doxygen
4. Standardize the runSimulation functions given in the scripts, add to the R package. 
5. We really need a better set of generateProposal functions. Perhaps MLE based?
6. Implement additional data models, create applicable API.
7. Extend OpenCL mode to multiple sampling algorithms. 
8. Clean up R level API
