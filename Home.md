**Welcome to the wiki for the `exciting-plus` GPU port!**

_Last updated: April 29, 2020 (WYP)_

***

Exciting-Plus is an electronic structure and density response code based on Time-Dependent Density Functional Theory (TD-DFT), with powerful downfolding capabilities achieved using Wannier functions. It uses the Linearly Augmented Plane Wave (LAPW) basis set, and was developed from the [`Elk`](http://elk.sourceforge.net/) and [`exciting`](http://exciting-code.org/) packages.

This GPU porting effort is focused on the density response part of the code, notably the implementation for the constrained Random Phase Approximation (cRPA), which can be used, among others, to estimate the values of the Hubbard _U_ and _J_ parameters.

The code is capable of running on multiple hardware platforms. The following list is a non-exhaustive sampling:
* `x86_64`: [Titan](https://www.olcf.ornl.gov/2019/06/28/farewell-titan/), [Jaguar](https://www.olcf.ornl.gov/2011/04/05/venerable-early-jaguar-system-retires/), [Kraken](https://www.nics.utk.edu/kraken-retrospective), [Beacon/ACF](https://www.nics.utk.edu/computing-resources/acf)
* `ibmppc64el`: [Summit](https://www.olcf.ornl.gov/olcf-resources/compute-systems/summit/)
* `aarch64`: NVIDIA [Jetson Nano](https://developer.nvidia.com/embedded/jetson-nano-developer-kit)

For more information, please refer to the following articles:
* Anton Kozhevnikov, Adolfo G. Eguiluz and Thomas C. Schulthess (2010), "Toward First Principles Electronic Structure Simulations of Excited States and Strong Correlations in Nano- and Materials Science", _SC '10: Proceedings of the 2010 ACM/IEEE International Conference for High Performance Computing, Networking, Storage and Analysis_, New Orleans, LA, 2010, pp. 1-10 doi:[10.1109/SC.2010.55](http://ieeexplore.ieee.org/stamp/stamp.jsp?tp=&arnumber=5644911&isnumber=5644843)
* Casey Eichstaedt, Yi Zhang, Pontus Laurell, Satoshi Okamoto, and Adolfo G. Eguiluz (2019), "Deriving models for the Kitaev spin-liquid candidate material &#945;-RuCl<sub>3</sub> from first principles", _Physical Review B_ *100*, 075110 (2019), doi:[10.1103/PhysRevB.100.075110](https://link.aps.org/doi/10.1103/PhysRevB.100.075110)

Disclaimer: Currently the code is undergoing a major optimization effort. Please e-mail us if you encounter any difficulties compiling/running, or would like to report a bug. Suggestions are welcome.
