This document describe the analysis pipeline found in the analysis_IM github repository.  In particular it describes the code in the python_km sub directory.  This code is almost entirely written in python and makes heavy use of the numpy and scipy libraries.  This document is meant to be a broad overview of code providing context and examples.  For detailed documentation of the individual functions and classes, please refer to the online documentation that is automatically generated from the module docstrings.  This documentation may be found [[here | http://www.cita.utoronto.ca/~kiyo/pydoc/python_km.html]].  Similar documentation for the helper library kiyopy can be found [[here | http://www.cita.utoronto.ca/~kiyo/pydoc/kiyopy.html]].

The analysis pipeline is broadly divided into two halves based on the format that the data takes.  These are the time stream and the map.  In the first half of the pipeline, the data is still in the digital time stream format in which is came from the telescope.  Example of procession that occurs in this half include calibration and rfi cleaning.  There is then a griding or map making process that compresses the time stream down to a map like object and an associated noise covariance matrix.  Once in a map like format, additional processing occurs doing things like foreground subtraction and power spectrum estimation.

# Time stream data format
The data comes from the telescope in a fits file format.  Generally it is broken into scans (in the current observing strategy there are 8 of these in each data file) and frequency windows (for spectrometer data there are also 8 of these).  Each scan contains a number of integration time bins (60 of 1 second each), and each time bin has 4 polarizations, 2 noise cal states (on, off) and a spectrum of frequencies (2048).  One of the key design philosophies of this pipeline is that the time stream data should never change format.  This means that for every step of the pipeline the input format is fits files similar to those produced by GBT, and the output format is the same.  This allows for steps of the pipeline to be easily dropped in and out of the analysis and have the whole thing still run.

For example: lets say we have a steps on the pipeline, one that applies some filter to the time stream data and another that flags bad data.  The pipeline looks as follows.

* raw gbt fits data -> flags bad data -> fits data -> filter -> fits data -> map making

Then, without changing any code, we also want to be able to do the following:

* raw gbt fits data -> filter -> fits data -> map making

or:

* raw gbt fits data -> flags bad data -> fits data -> map making

or even:

* raw gbt fits data -> map making

The advantages are as follows:

* Can add and remove modules at will to see what effect they have.
* Can replace modules, make better ones and compare results trivially.
* Can write modules without understanding or breaking the other ones.
* Can independently test modules.
* Don't have to wait for a monolithic code to be written before we start testing and evaluating algorithms.

Note that with this modular set up there is no reason that a module would have to be written in a particular language.  However, if you do decide to use python for your module, I have written some infrastructure that will greatly facilitate things.

# Tips and Nuances

### Dependancies
This code depends on the Kiyo's
personal utilities package: kiyopy (available from github, user: kiyo-masui) as
well as several external packages: scipy, numpy, ephem, pyfits.

Note that for the paths to the different packages in the subdirectories to work
out, the python interpreter should be invoked from the python_km directory. i.e.:

python core/test_data_block.py

not :

cd core

python test_data_block.py

This will make a difference for code that depends on code in a different
directory.

Ideally, any code pushed back to the github repository should be tested and
pass the test suit (python test_*).  Also please be conscious of backward
compatibility.

### Environment Variables:

Environment variable are used in the input files so that the same input file
can be used on different systems (and by different users) without changing the
input file (pain in the ass if this input file is versioned!).  Currently I am
using two environment variables which any user should set in their .bashrc or
.tcshrc.

* $GBT10B_DATA - Points to raw GBT data. Must be readable but doesn't have to be
writable.
* $GBT10B_OUT - Points to the directory where outputs and intermediate files are
stored.  The programs will build subdirectories in this one.  Must be writable.

In addition your $PYTHONPATH variable MUST
begin with a ':'.  The ':' is like adding a blank string
to your python path and tells the interpreter that the current working
directory is to be added to the path.






