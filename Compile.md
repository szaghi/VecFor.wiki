VecFor has been developed on GNU/Linux architecture. Other OS are not supported (and in general there is no best alternative to GNU/Linux :-).

#### Compiler Support
[![Compiler](https://img.shields.io/badge/GNU%20Gfortran%20Compiler-build%20pass%20with%20v4.9.2+-brightgreen.svg)]()

[![Compiler](https://img.shields.io/badge/Intel%20Fortran%20Compiler-build%20pass%20with%20v15.x+-brightgreen.svg)]()

[![Compiler](https://img.shields.io/badge/IBM%20XL%20Fortran%20Compiler-not%20tested-yellow.svg)]()

[![Compiler](https://img.shields.io/badge/g95%20Fortran%20Compiler-not%20tested-yellow.svg)]()

[![Compiler](https://img.shields.io/badge/NAG%20Fortran%20Compiler-not%20tested-yellow.svg)]()

[![Compiler](https://img.shields.io/badge/PGI%20Fortran%20Compiler-not%20tested-yellow.svg)]()

VecFor is based only one stand-alone Fortran module, the library sources are placed inside `src/lib`.

To compile it simply type
```shell
fc -c vecfor.F90
```
where `fc` must be replaced with your compiler command, e.g. `gfortran`, `ifort`, `xlf`, etc...

To automatize some stuffs (building a static or dynamic linkable library, building API documentation, performing coverage and regression analysis) [FoBiS.py](https://github.com/szaghi/FoBiS) is used within the provided fobos file.

### Compiling by means of FoBiS.py

FoBiS.py is a KISS tool for automatic building of modern Fortran projects. Providing very few options, FoBiS.py is able to build almost automatically complex Fortran projects with cumbersome inter-modules dependency. This removes the necessity to write complex makefile. Moreover, providing a very simple options file (in the FoBiS.py nomenclature indicated as `fobos` file) FoBiS.py can substitute the (ab)use of makefile for other project stuffs (build documentations, make project archive, etc...). VecFor is shipped with a fobos file that can build the library in both _static_ and _shared_ forms and also build the `src/tests/` programs. The provided fobos file has several building modes.

#### Listing fobos building modes
Typing:
```bash
FoBiS.py build -lmodes
```
the following message should be printed:
```bash
The fobos file defines the following modes:
  - "vecfor-static-gnu" Build VecFor library in static release mode with GNU gfortran
  - "vecfor-static-gnu-debug" Build VecFor library in static debug mode with GNU gfortran
  - "vecfor-shared-gnu" Build VecFor library in shared release mode with GNU gfortran
  - "vecfor-shared-gnu-debug" Build VecFor library in shared debug mode with GNU gfortran
  - "vecfor-static-intel" Build VecFor library in static release mode with Intel Fortran
  - "vecfor-static-intel-debug" Build VecFor library in static debug mode with Intel Fortran
  - "vecfor-shared-intel" Build VecFor library in shared release mode with Intel Fortran
  - "vecfor-shared-intel-debug" Build VecFor library in shared debug mode with Intel Fortran
  - "vecfor-static-gnu-coverage" Build VecFor library in static release coverage mode with GNU gfortran
```
The modes should be self-explicative: `shared` and `static` are the modes for building (in realese, optimized form) the shared and static versions of the library, respectively. The other modes are the same, but in debug form instead of release one. `-gnu` use the `GNU gfortran` compiler while `-intel` the Intel one.

#### Building the library
The `shared` or `static` directories are created accordingly to the form of the library built. The compiled objects and mod files are placed inside this directory, as well as the linked library.
##### Release shared library
```bash
FoBiS.py build -mode vecfor-shared-gnu
```
##### Release static library
```bash
FoBiS.py build -mode vecfor-static-gnu
```
##### Debug shared library
```bash
FoBiS.py build -mode vecfor-shared-gnu-debug
```
##### Debug static library
```bash
FoBiS.py build -mode vecfor-static-gnu-debug
```

#### Building the tests
The `src/tests` directory contains the fobos file for building tests programs.
##### Release tests
```bash
FoBiS.py build -f src/tests/fobos
```
##### Debug tests
```bash
FoBiS.py build -f src/tests/fobos -mode gnu-debug
```

#### Listing fobos rules
Typing:
```bash
FoBiS.py rule -ls
```
the following message should be printed:
```bash
The fobos file defines the following rules:
  - "makedoc" Rule for building documentation from source files
       Command => rm -rf doc/html/*
       Command => ford doc/main_page.md
       Command => cp -r doc/html/publish/* doc/html/
  - "makecoverage" Rule for performing coverage analysis
       Command => FoBiS.py build -f src/tests/fobos -mode gnu-coverage
       Command => ./build/tests/simple
  - "coverage-analysis" Rule for performing coverage analysis and saving reports in markdown
       Command => FoBiS.py build -f src/tests/fobos -mode gnu-coverage
       Command => ./build/tests/simple
       Command => gcov -o ./build/lib/obj/ src/lib/vecfor.f90
       Command => FoBiS.py rule -gcov_analyzer wiki/ Coverage-Analysis
       Command => rm -f *.gcov
  - "deldoc" Rule for deleting documentation
       Command => rm -rf doc/html/*
  - "maketar" Rule for making tar archive of the project
       Command => tar -czf vecfor.tar.gz *
```
The rules should be self-explicative.
