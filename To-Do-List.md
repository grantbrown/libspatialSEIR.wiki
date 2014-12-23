1. Extend OpenCL mode to multiple sampling algorithms
   
   1a. Start brainstorming ways to make OpenCL code more general - sampler compatability layer?
2. Consider trimming down the embedded version of clBLAS
3. Add standardized prediction capability, rather than doing it post-hoc in R
4. Add the ability to specify ~~prior parameters for the spatial dependence vector, and~~ non-zero prior means for the linear predictors. 
5. Consider [this](http://cellperformance.beyond3d.com/articles/2006/05/demystifying-the-restrict-keyword.html) kind of optimization. We're dealing a lot with pointers to non-aliased arrays which the compiler may not have enough information to optimize.