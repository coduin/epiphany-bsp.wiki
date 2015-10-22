This page has been moved to the [EBSP documetation](http://codu.in/ebsp/docs/)

***

The [Bulk Synchronous Parallel (BSP)](http://en.wikipedia.org/wiki/Bulk_synchronous_parallel)
computing model is a model for designing parallel algorithms. It provides
a description of how parallel computation should be 
carried out. Programs written with this model consist of
a number of supersteps, which in turn consist of local 
computations and non-blocking communication. A (barrier)
synchronisation at the end of such a step is used to guarantee
occurance of all communications within a step.

This library (EBSP) provides an implementation of the model on top of the Epiphany SDK (ESDK). 
This allows the BSP computing model to be used with the Epiphany
architecture developed by [Adapteva](http://www.adapteva.com).
In particular this library has been implemented and tested on the 
[Parallella](http://www.parallella.org) board. Our goal is to
allow current BSP programs to be run on the Epiphany architecture
with minimal modifications. We believe the BSP model is a good starting point
for anyone new to parallel algorithms, and our goal for this library is to provide an easy way
to implement parallel programs on the Epiphany architecture, without having to resort directly
to the Epiphany SDK.

# Resources

* [BSP Model][1]
* [Getting Started With EBSP][2]
* [Minimal Example][3]

[1]: BSP-Model          "Wiki: BSP Model"
[2]: Getting-Started    "Wiki: Getting Started"
[3]: Minimal-Example    "Wiki: Minimal Example"