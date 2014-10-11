# Standard data product capture  

([brian](https://github.com/brianthomas), [timj](https://github.com/timj))
 
Any user of the data format can put "standard" astronomical data within it. These data products are easily recognized as their type of data product. Standard data products include multi-dimensional images, tables and spectra.


_Comments_

* Spectra are a special case of multi-dimensional image so probably don't need a separate call out.
* How many dimensions need to be supported? HDF5 supports 32, HDS and Fortran 7.
* Do tables have to support N-dimensional data in cells?
* What data types? Obviously whatever FITS/HDS supports but what about quad doubles?
