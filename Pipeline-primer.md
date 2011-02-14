This document describe the analysis pipeline found in the analysis_IM github repository.  In particular it describes the code in the python_km sub directory.  This code is almost entirely written in python and makes heavy use of the numpy and scipy libraries.

The analysis pipeline is broadly divided into two halves: the time stream and the map.  The time stream is the 