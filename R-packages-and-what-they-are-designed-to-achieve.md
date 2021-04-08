A few packages are being developed for Humlab speech, and this page describes what each package contributes to the whole of the R environment provided in the infrastructure.

## superassp

This package provides functions that produce signal files in the SSFF format. The underlying code may however be the result of a Praat, Matlab or Python call, wrapped by an R skeleton that creates a signal track. It also provides functions that can create an read files in an additional signal file format (sparse slices) for partially defined signal track data. The package also re-exports all the functions of the `wrassp` package, and all SSFF generating functions in `superassp` is also designed to function similar to the `wrassp` functions with regards to how the names of signals files and start and end time of processing are supplied. The user should not need to load `wrassp`, only `superassp`.

Since the package glues together several different mechanisms for doing the heavy lifting in the signal processing under a unifying R package umbrella, this package will require some initial work outside of R to set up properly.

## reindeer 

This package provides functions for working with [Emu](https://github.com/IPS-LMU/emuR) speech databases. Contrary to EmuR, it is `superassp` agnostic and will accept any well-behaving, and SSFF generating function when generating signal tracks. It will also contain the function which affords computing extracting of sparsely defined acoustic measurements in a database context. 

The functionality of [EmuR](https://github.com/IPS-LMU/emuR) that the user needs to be exposed to in the context of Humlab-speech is re-exported, which means that the user should not need to explicitly load the `EmuR` package in their session. This design goal aims to achieve a view of the EmuR functionality that does not contain all the legacy code and superfluous functions and functionalities.

The package is entirely focused on presenting and providing functionality to the user of the infrastructure, which means that the convert_*, autobuild and so on functions are left in the `emuR` package for more advanced users and admins. After all, once `reindeer`is loaded, you can always access any `emuR` function using the `emuR::<function>` syntax (which is preferred form anyway in packaged code). 

## eloquent.researcher

This purpose serves no purpose outside of the Humlab-speech environment. It is designed to be the one package that is always loaded when the user starts an R session on the server. It will make sure that the user has an updated copy of the database in their Data folder (git checkout), and set up a database handle **EMUDB** that points to it. That way, the user can start querying the database directly at startup.

