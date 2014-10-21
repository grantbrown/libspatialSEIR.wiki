1. Extend OpenCL mode to multiple sampling algorithms
   
   1a. Start brainstorming ways to make OpenCL code more general - sampler compatability layer?
2. Consider trimming down the embedded version of clBLAS
3. Get the installation process working on Windows machines (really close to ready)

   3a. Put together a reasonable subset of boost to distribute alongside library (math and random + dependencies)
   
   3b. Continue to refine CMakeLists.txt
   
   3c. Add installation instructions

4. Add standardized prediction capability, rather than doing it post-hoc in R
5. Better document non-boost RandomNumberProvider capabilities, or drop it to simplify build process and code. (see 3a)
