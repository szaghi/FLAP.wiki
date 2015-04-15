FLAP has been developed on GNU/Linux architecture. Other OS are not supported (and in general there is no best alternative to GNU/Linux :-).

#### Compiler Support
[![Compiler](https://img.shields.io/badge/GNU%20Gfortran%20Compiler-build%20pass%20with%20v4.9.2+-brightgreen.svg)]()

[![Compiler](https://img.shields.io/badge/Intel%20Fortran%20Compiler-build%20pass%20with%20v12.x+-brightgreen.svg)]()

[![Compiler](https://img.shields.io/badge/IBM%20XL%20Fortran%20Compiler-not%20tested-yellow.svg)]()

[![Compiler](https://img.shields.io/badge/g95%20Fortran%20Compiler-not%20tested-yellow.svg)]()

[![Compiler](https://img.shields.io/badge/NAG%20Fortran%20Compiler-not%20tested-yellow.svg)]()

[![Compiler](https://img.shields.io/badge/PGI%20Fortran%20Compiler-not%20tested-yellow.svg)]()

FLAP relies on 4 modules:
+ [Data_Type_Command_Line_Interface](https://github.com/szaghi/FLAP/blob/master/src/Data_Type_Command_Line_Interface.f90);
+ [IR_Precision](https://github.com/szaghi/FLAP/blob/master/src/IR_Precision.f90);
+ [Lib_Strings](https://github.com/szaghi/FLAP/blob/master/src/Lib_Strings.f90);
+ [Lib_IO_Misc](https://github.com/szaghi/FLAP/blob/master/src/Lib_IO_Misc.f90).

The most easy way to compile FLAP is to use [FoBiS.py](https://github.com/szaghi/FoBiS) within the provided fobos file.

Consequently, it is strongly encouraged to install [FoBiS.py](https://github.com/szaghi/FoBiS#install).

### Compiling by means of FoBiS.py

FoBiS.py is a KISS tool for automatic building of modern Fortran projects. Providing very few options, FoBiS.py is able to build almost automatically complex Fortran projects with cumbersome inter-modules dependency. This removes the necessity to write complex makefile. Moreover, providing a very simple options file (in the FoBiS.py nomenclature indicated as `fobos` file) FoBiS.py can substitute the (ab)use of makefile for other project stuffs (build documentations, make project archive, etc...). FLAP is shipped with a fobos file that can build the library in both _static_ and _shared_ forms and also build the `Test_Driver` program. The provided fobos file has several building modes.

#### Listing fobos building modes
Typing:
```bash
FoBiS.py build -lmodes
```
the following message should be printed:
```bash
The fobos file defines the following modes:
 - "shared-gnu"
  - "static-gnu"
  - "test-driver-gnu"
  - "shared-gnu-debug"
  - "static-gnu-debug"
  - "test-driver-gnu-debug"
  - "shared-intel"
  - "static-intel"
  - "test-driver-intel"
  - "shared-intel-debug"
  - "static-intel-debug"
  - "test-driver-intel-debug"
```
The modes should be self-explicative: `shared`, `static` and `test-driver` are the modes for building (in realese, optimized form) the shared and static versions of the library and the Test Driver program, respectively. The other 3 modes are the same, but in debug form instead of release one. `-gnu` use the `GNU gfortran` compiler while `-intel` the Intel one.

#### Building the library
The `shared` or `static` directories are created accordingly to the form of the library built. The compiled objects and mod files are placed inside this directory, as well as the linked library.
##### Release shared library
```bash
FoBiS.py build -mode shared-gnu
```
##### Release static library
```bash
FoBiS.py build -mode static-gnu
```
##### Debug shared library
```bash
FoBiS.py build -mode shared-gnu-debug
```
##### Debug static library
```bash
FoBiS.py build -mode static-gnu-debug
```

#### Building the Test Driver program
The `Test_Driver` directory is created. The compiled objects and mod files are placed inside this directory, as well as the linked program.
##### Release test driver program
```bash
FoBiS.py build -mode test-driver-gnu
```
##### Debug test driver program
```bash
FoBiS.py build -mode test-driver-gnu-debug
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
  - "deldoc" Rule for deleting documentation
       Command => rm -rf doc/html/*
  - "maketar" Rule for making tar archive of the project
       Command => tar -czf FLAP.tar.gz *
  - "makecoverage" Rule for performing coverage analysis
       Command => FoBiS.py clean -mode test-driver-gnu
       Command => FoBiS.py build -mode test-driver-gnu -coverage
       Command => ./Test_Driver/Test_Driver
       Command => ./Test_Driver/Test_Driver -v
       Command => ./Test_Driver/Test_Driver -s 'Hello FLAP' -i 2
       Command => ./Test_Driver/Test_Driver 33.0 -s 'Hello FLAP' --integer_list 10 -3 87 -i 3 -r 64.123d0  --boolean --boolean_val .false.
  - "coverage-analysis" Rule for performing coverage analysis and saving reports in markdown
       Command => FoBiS.py clean -mode test-driver-gnu
       Command => FoBiS.py build -mode test-driver-gnu -coverage
       Command => ./Test_Driver/Test_Driver
       Command => ./Test_Driver/Test_Driver -v
       Command => ./Test_Driver/Test_Driver -s 'Hello FLAP' -i 2
       Command => ./Test_Driver/Test_Driver 33.0 -s 'Hello FLAP' --integer_list 10 -3 87 -i 3 -r 64.123d0  --boolean --boolean_val .false.
       Command => gcov -o Test_Driver/obj/ src/*
       Command => FoBiS.py rule -gcov_analyzer wiki/ Coverage-Analysis
       Command => rm -f *.gcov
```
The rules should be self-explicative.

### Compiling without FoBiS.py

Bad choice :-)

However, the following is the Hierarchical dependencies list for building the library and the test diver program:
+ src/IR_Precision.f90
+ src/Data_Type_Command_Line_Interface.f90
  + src/IR_Precision.f90
  + src/Lib_IO_Misc.f90
  + src/Lib_Strings.f90
+ src/Lib_IO_Misc.f90
  + src/IR_Precision.f90

The complete ordered dependencies list is:
1. src/IR_Precision.f90
2. src/Lib_IO_Misc.f90
3. src/Lib_Strings.f90
4. src/Data_Type_Command_Line_Interface.f90
5. src/Test_Driver.f90

A possible makefile (generated by FoBiS.py...) to be used with a compatible GNU Make tool is:

```makefile
#!/usr/bin/make

#main building variables
DSRC    = src/
DOBJ    = Test_Driver/obj/
DMOD    = Test_Driver/mod/
VPATH   = $(DSRC) $(DOBJ) $(DMOD)
DEXE    = Test_Driver/
MKDIRS  = $(DOBJ) $(DMOD) $(DEXE)
LIBS    =
FC      = ifort
OPTSC   = -cpp -c -assume realloc_lhs -O3 -module Test_Driver/mod/
OPTSL   = -O3 -module Test_Driver/mod/
PREPROC =
LCEXES  = $(shell echo $(EXES) | tr '[:upper:]' '[:lower:]')
EXESPO  = $(addsuffix .o,$(LCEXES))
EXESOBJ = $(addprefix $(DOBJ),$(EXESPO))

#auxiliary variables
COTEXT  = "Compiling $(<F)"
LITEXT  = "Assembling $@"

#building rules
$(DEXE)Test_Driver: $(MKDIRS) $(DOBJ)Test_Driver.o
        @rm -f $(filter-out $(DOBJ)Test_Driver.o,$(EXESOBJ))
        @echo $(LITEXT)
        @$(FC) $(OPTSL) $(PREPROC) $(DOBJ)*.o $(LIBS) -o $@
EXES := $(EXES) Test_Driver

$(DOBJ)ir_precision.o: src/IR_Precision.f90
        @echo $(COTEXT)
        @$(FC) $(OPTSC) $(PREPROC)  $< -o $@

$(DOBJ)Test_Driver.o: src/Test_Driver.f90 \
        $(DOBJ)ir_precision.o \
        $(DOBJ)data_type_command_line_interface.o \
        $(DOBJ)lib_io_misc.o
        @echo $(COTEXT)
        @$(FC) $(OPTSC) $(PREPROC)  $< -o $@

$(DOBJ)lib_strings.o: src/Lib_Strings.f90 \
        $(DOBJ)ir_precision.o
        @echo $(COTEXT)
        @$(FC) $(OPTSC) $(PREPROC)  $< -o $@

$(DOBJ)data_type_command_line_interface.o: src/Data_Type_Command_Line_Interface.f90 \
        $(DOBJ)ir_precision.o \
        $(DOBJ)lib_io_misc.o \
        $(DOBJ)lib_strings.o
        @echo $(COTEXT)
        @$(FC) $(OPTSC) $(PREPROC)  $< -o $@

$(DOBJ)lib_io_misc.o: src/Lib_IO_Misc.f90 \
        $(DOBJ)ir_precision.o \
        $(DOBJ)lib_io_misc.o \
        $(DOBJ)lib_strings.o
        @echo $(COTEXT)
        @$(FC) $(OPTSC) $(PREPROC)  $< -o $@

#phony rules
.PHONY : $(MKDIRS)
$(MKDIRS):
        @mkdir -p $@
.PHONY : cleanobj
cleanobj:
        @echo deleting objects
        @rm -fr $(DOBJ)
.PHONY : cleanmod
cleanmod:
        @echo deleting mods
        @rm -fr $(DMOD)
.PHONY : cleanexe
cleanexe:
        @echo deleting exes
        @rm -f $(addprefix $(DEXE),$(EXES))
.PHONY : clean
clean: cleanobj cleanmod
.PHONY : cleanall
cleanall: clean cleanexe
```
