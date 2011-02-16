This document describe the analysis pipeline found in the analysis_IM github repository.  In particular it describes the code in the python_km sub directory.  This code is almost entirely written in python and makes heavy use of the numpy and scipy libraries.  This document is meant to be a broad overview of code providing context and examples.  For detailed documentation of the individual functions and classes, please refer to the online documentation that is automatically generated from the module docstrings.  This documentation may be found [[here | http://www.cita.utoronto.ca/~kiyo/pydoc/python_km.html]].  Similar documentation for the helper library kiyopy can be found [[here | http://www.cita.utoronto.ca/~kiyo/pydoc/kiyopy.html]].

The analysis pipeline is broadly divided into two halves based on the format that the data takes.  These are the time stream, and the map.  In the first half of the pipeline, the data is still in the digital time stream format in which it came from the telescope.  Example of processing that occurs in this half include calibration and rfi cleaning.  There is then a gridding or map making process that compresses the time stream down to a map like object and an associated noise covariance matrix.  Once in a map like format, additional processing occurs doing things like foreground subtraction and power spectrum estimation.

[[Time Stream Data Format]]

[[Map Data Format]]

[[Pipeline]]

[[Setting Up and Getting Started]]


# Time stream data format
The data comes from the telescope in a fits file format.  Generally it is broken into scans (in the current observing strategy there are 8 of these in each data file) and frequency windows (for spectrometer data there are also 8 of these).  Each scan contains a number of integration time bins (60 of 1 second each), and each time bin has 4 polarizations, 2 noise cal states (on, off) and a spectrum of frequencies (2048).  One of the key design philosophies of this pipeline is that the time stream data should never change format.  This means that for every stage of the pipeline the input format is fits files similar to those produced by GBT, and the output format is the same.  This allows for stages of the pipeline to be easily dropped in and out of the analysis and have the whole thing still run.

For example: lets say we have a stage in the pipeline, one that applies some filter to the time stream data and another that flags bad data.  The pipeline looks as follows.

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

## Pipeline stages

We have already seen that we want to divide our pipeline up into independent stages.  To simplify the stitching of many stages together, the module pipeline.manager exists.  It allows you to build a complete pipeline made of many independent stages and have all the input parameters for all the stages in the same file.  Dropping stages in and out of the pipeline is easy.  This comes with a catch though, all stages must conform to a particular format to be executed by the pipeline manager (I actually think this is an advantage, since everyone will be writing similar looking code).  The particulars should in the module documentation for pipeline.manager (once I write it) but I will summarize it here.

* A pipeline stage must be a class.
* A pipeline stage must read all of its input parameters (including the list of files to process, output directory, any stage dependant configuration, etc.) using the kiyopy.parse_ini module.  No parameters passed on the command line, and obviously avoid hard coding any settings that will frequently change.
* A stage's input parameter names must all start with 2 letters unique to that stage followed by an underscore.  Use parse_ini's prefix functionality for this.
* The stage's __init__ method should accept three parameters: A file name or dictionary filled with the input parameters for the stage (which is then passed along to parse_ini), the number of processors to use nprocessors (default 1.  accept this parameter even if you have not yet threaded you stage.), and a feedback level parameter telling the module how much noise to make (default 2, range 0-10).
* The stage must have a method named execute() that causes the entire analysis for that stage to be performed.

## Modules for time stream format

### core.DataBlock
The most important module in the time stream part of the pipeline is the core.data_block module which defines the DataBlock object.  The DataBlock object holds exactly 1 scans and 1 frequency windows worth of data.  That means that reading a fits file with 8 scans and 8 windows will give you 64 DataBlock objects.  Each DataBlock holds ALL the information required to make a new fits file.  This class enforces the policy that while data is in time stream format, each part of the pipeline should read and write data in the same (fits) format.

The actual data may be found in an attribute of the DataBlock object: DataBlock.data.  This is a numpy masked array object, which to a first approximation may be treated as a numpy array.  The data array is 4 dimensional with the 4 axes corresponding to time, polarization, cal state and frequency. Feel free to modify and update the entries of a DataBlock.data object, but to completely replace the data array (with for instance an array of a different shape or data type), use the DataBlock.set_data method.  You should not need to do this very often.

The fits file stores much more information than just the data.  For instance it stores time stamps and pointing information.  I call these extra data 'fields'.  You can get access to this information through the DataBlock.field attribute.  The field attribute is a python dictionary and is thus normally indexed with strings not integers (i.e. DataBlock.field['field_name']).  Every entry in field is a 1D numpy array.  The length of the array is always the length of one of the data array dimensions.  This is best illustrated with an example.  One of the entries in DataBlock.field is 'CAL' which is an array of strings giving the cal state ('T' of 'F').  The 3rd dimension of the data array is normally length 2, so DataBlock.field['CAL'] = array(['T', 'F']).  The local sidereal time is found in the 'LST' field.  Obviously this quantity varies over the data time axis.  Lets assume that the 1sy axis of the data attribute is length 60 (60 second scan with 1 second integrations).  Then DataBlock.field['LST'] is an array with length 60.  The DataBlock object keeps track which axis corresponds to each field in another dictionary DataBlock.field_axes.  DataBlock.field_axes['CAL'] = ('cal',) and DataBlock.field_axes['LST'] = ('time',) (these are stored as tuples in case I want to eventually implement multidimensional fields).  For many fields, field_axis is just an empty tuple, in which case the associated field data is just a scalar.  The 'SCAN' field is an example, since each DataBlock object has a scan number (ex. DataBlock.field['SCAN'] = 42, DataBlock.field_axes['SCAN'] = ()).

Fields may be read or modified in place by accessing the DataBlock.field dictionary, but to replace a field entirely or to make a new field, use the DataBlock.set_field method.  For a full list of the fields that are normally read from a fits file see the source code for core.fitsGBT.

There frequency of each channel is not stored in the fits file, only the information required to calculate the frequency (the centre frequency and the frequency channel spacing).  For this reason, the DataBlock object has a calc_freq method.  After calling DataBlock.calc_freq(), there will be a DataBlock.freq attribute that is an 1D array with the same length at the frequency dimension of the data array (We don't store this in the field dictionary because all entries of the field dictionary are stored in fits files when written to disk).  Frequencies are in Hz.  Also pointing is stored as in the inconvenient AzEl coordinates and time as a UTC string instead of a more convenient float.  The conversions are made using DataBlock.calc_pointing() and DataBlock.calc_time() and can then be found in DataBlock.ra, DataBlock.dec and DataBlock.time.  All are 1D arrays with length shape(DataBlock.data)[0].

Finally DataBlock has a history attribute (also implemented as a python dictionary) that keeps a complete history of the data, including every time it has been read, written or modified.  Every time you do something to the data, you should update it using the DataBlock.add_history method.  You can inspect the history with the DataBlock.print_history method.

### core.fitGBT
The next module you have to worry about is core.fitsGBT which allows you to read and write DataBlocks from and to fits files.  The module doc strings should be relatively self explanatory so I won't go into details.

### time_stream.base_single
Base class for making an analysis stage.  Eliminates all the boiler plate of reading in fits files and looping over them.  More on this to come.

# Quick Start Guide

### Dependancies
Make sure you have all the dependencies listed below.  On the CITA machine chime, you can resolve all dependencies by pointing to my python libraries.  Type (for a bash shell, in 'csh export XXX=stuff' -> 'setenv XXX stuff'):

```bash
module load gcc python
export PYTHONPATH=":/cita/h/home-3/kiyo/programs/python/lib:/cita/h/home-3/kiyo/programs/python/lib/python2.6/site-packages:$PYTHONPATH"
```
Add these lines to your .bachrc or .tcshrc.

### Getting the code
Now check out the code.  Note that these instructions can be adapted to get the kiyopy library if you are not pointing to my installation; check out the library and add it to your PYTHONPATH.  If you want to eventually have write privileges to the code repository you will need a github account with an ssh key set up.  I provide two sets of instructions, the first if you have a git hub account working (recommended), the second if you don't.  It isn't hard to change a repository without write permissions to one that does after the fact.

If you a github account set up:

```bash
# Check that you have access to github
ssh git@github.com
# Check out a copy of the code
git clone git@github.com:kiyo-masui/analysis_IM.git
```
If you want repository write permissions, you need to contact kiyo with your git user name.

If you do not have a git hub accout:

```bash
git clone git://github.com/kiyo-masui/analysis_IM.git
```

### Compile Aravind's rfi code (optional)

If you need the rfi flagger code:
```bash
cd analysis_IM/an
swig -python rfi.i
python setup.py build_ext --inplace
cd ../..
```


### Making sure it all works

To make sure it all works, try some of the unit tests:

```bash
cd analysis_IM/python_km
python core/test_data_block.py
python core/test_algebra.py
python core/test_fitsGBT.py
python map/test_tools.py
python pipeline/test_manager.py
```

### Finishing
To finish up, you will probably want set up the appropriate environment variables to point to the data.  See the text on the topic below.

# Tips and Nuances

## Dependancies
This code depends on the Kiyo's
personal utilities package: kiyopy (available from github, user: kiyo-masui) as
well as several external packages: scipy, numpy, ephem, pyfits.  Also, parts of the code require python > 2.6 and numpy > 1.3/scipy 0.7 (however there are features in the numpy 1.5/scipy 0.8 that I would eventually like to exploit, so if you have the option, download these).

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

## Environment Variables:

Environment variable are used in the input files so that the same input file
can be used on different systems (and by different users) without changing the
input file (pain in the ass if this input file is versioned!).  Currently I am
using two environment variables which any user should set in their .bashrc or
.tcshrc.

* $GBT10B_DATA - Points to raw GBT data. Must be readable but doesn't have to be
writable.  On the CITA chime machine this can be found in '/mnt/raid-cita/tchang/wiggleZ/GBT10B_036/'
* $GBT10B_OUT - Points to the directory where outputs and intermediate files are
stored.  The programs will build subdirectories in this one.  Must be writable.

In addition your $PYTHONPATH variable MUST
begin with a ':'.  The ':' is like adding a blank string
to your python path and tells the interpreter that the current working
directory is to be added to the path.

## Compiling
Aravind's RFI code needs to be complied.

```bash
cd analysis_IM/an
swig -python rfi.i
python setup.py build_ext --inplace
```

Nothing else needs to be compiled at this time.


# Contact

Do not hesitate to contact Kiyo if any of this seems unclear or if the information you need is simply missing.  I'm doing my best to keep the documentation complete and up to date, but I will no doubt fail.

