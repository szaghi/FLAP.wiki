As a practical example of FLAP usage a testing program named __Test_Driver__ is provided. You can compile with Fortran compiler supporting modern standards (2003+). Note that the dependency hierarchy of modules USE statement must be respected in order to successfully compile the program. If you are tired by frustrating usage of makefiles & co. you can try [FoBiS.py](https://github.com/szaghi/FoBiS) for building the program. A _fobos_ file is provided with FLAP, see the [[Compiling instructions|Compile]].

After the testing program has been compiled, try it without arguments, i.e. from FLAP root directory type
```bash
./Test_Driver/Test_Driver
```
You should read something like
```bash
+--> Test_Driver, a testing program for FLAP library
+--> Parsing Command Line Arguments
|--> Error: the Command Line Interface requires at least 1 arguments to be passed whereas only 0 have been!
|--> The Command Line Interface (CLI) has the following options
|-->   Test_Driver  [value] --string value [--integer value] [--real value] [--boolean] [--boolean_val value] [--integer_list value#1 value#2 value#3] [--help] [--version]
|--> Each Command Line Argument (CLA) has the following meaning:
|-->   [value]
|-->     Positional real input
|-->     It is a positional CLA having position "1-th"
|-->     It is a optional CLA which default value is "1.0"
|-->   [--string value] or [-s value]
|-->     String input
|-->     It is a non optional CLA thus must be passed to CLI
|-->   [--integer value] or [-i value] with value chosen in: (1,3,5)
|-->     Integer input with fixed range
|-->     It is a optional CLA which default value is "1"
|-->   [--real value] or [-r value]
|-->     Real input
|-->     It is a optional CLA which default value is "1.0"
|-->   [--boolean] or [-b]
|-->     Boolean input
|-->     It is a optional CLA which default value is ".false."
|-->   [--boolean_val value] or [-bv value]
|-->     Valued boolean input
|-->     It is a optional CLA which default value is ".true."
|-->   [--integer_list value#1 value#2 value#3] or [-il value#1 value#2 value#3]
|-->     Integer list input
|-->     It is a optional CLA which default value is "1 8 32"
|-->   [--help] or [-h]
|-->     Print this help message
|-->     It is a optional CLA
|-->   [--version] or [-v]
|-->     Print version
|-->     It is a optional CLA
|--> Usage examples:
|-->   -) Test_Driver -s 'Hello FLAP'
|-->   -) Test_Driver -s 'Hello FLAP' -i -2 # printing error...
|-->   -) Test_Driver -s 'Hello FLAP' -i 3 -r 33.d0
|-->   -) Test_Driver -s 'Hello FLAP' -integer_list 10 -3 87
|-->   -) Test_Driver 33.0 -s 'Hello FLAP' -i 5
|-->   -) Test_Driver -string 'Hello FLAP' -boolean
```
Notice that an error is echoed: the signature of the program CLI require at least one argument! As a matter of fact, the `--string value` argument is not enclosed into brackets thus means that it a **required** argument. Now run the program with at least the `--string` argument
```bash
./Test_Driver/Test_Driver --string 'Hi all!' -i 3
```
You should read something like
```bash
+--> Test_Driver, a testing program for FLAP library
+--> Parsing Command Line Arguments
+--> Your Test_Driver calling has the following arguments values:
|--> String          input = Hi all!
|--> Real            input = +0.100000000000000E+001
|--> Integer         input = +3
|--> Boolean         input =  F
|--> Valued boolean  input =  T
|--> Positional real input = +0.100000000000000E+001
+--> Integer list inputs:
|--> Input(1) = +1
|--> Input(2) = +8
|--> Input(3) = +32
```
Now let us test some interesting features. What happen if we pass a wrong value for the `--integer` argument?
```bash
./Test_Driver/Test_Driver --string 'I am wrong integer!' -i 2
```
You should read something like
```bash
+--> Test_Driver, a testing program for FLAP library
+--> Parsing Command Line Arguments
|--> Error: the value of CLA "--integer" must be chosen in: (1,3,5) but "+2" has been passed!
```
Nice!
