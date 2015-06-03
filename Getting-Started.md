To start using FLAP and declaring your CLI, you must import its main module:
```fortran
USE Data_Type_Command_Line_Interface
```

This module exposes only one object, namely `Type_Command_Line_Interface`.

To start using FLAP you must obviously define a CLI object:

```fortran
type(Type_Command_Line_Interface):: CLI
```

Now that you have your CLI declared you can start using it. The API to handle it follows.

### <a name="API"></a>API

The main CLI object, that is the only one you must know, is a *Type_Command_Line_Interface* object. It has all attributes necessary for its internal operations defined as *private*, thus you should not care about them. The interaction with the library is safely performed by means of only the public methods available. However, some useful attributes are public in order to facilitates some minor tasks (e.g. printing authors list).

Essentially, for building up and using a minimal CLI you should follow the 4 steps:

###### 1. declare a CLI variable:
```fortran
type(Type_Command_Line_Interface):: cli
```

###### 2. adding one or more CLA definition to the CLI:
```fortran
call cli%add(switch='-o',help='Output file name',def='myfile.md',error=error)
```
more details on how declare a CLA are reported in the followings;

###### 3. parsing the actually passed command line arguments:
```fortran
call cli%parse(error=error)
```
more details on parsing method are reported in the followings;

###### 4. getting parsed values and storing into user-defined variables:
```fortran
call cli%get(switch='-o',val=OutputFilename,error=error)
```
_OutputFilename_ and _error_ being previously defined variables.

#### CLI Methods API

Assuming that you have stated:

```fortran
USE Data_Type_Command_Line_Interface
type(Type_Command_Line_Interface):: CLI
```
the following are the complete APIs of all public CLI methods

+ [[free|CLI-Method-free]]
+ [[init|CLI-Method-init]]
+ [[add_group|CLI-Method-add_group]]
+ [[add|CLI-Method-add]]
+ [[passed|CLI-Method-passed]]
+ [[defined_group|CLI-Method-defined_group]]
+ [[defined|CLI-Method-defined]]
+ [[set_mutually_exclusive_groups|CLI-Method-set_mutually_exclusive_groups ]]
+ [[run_command|CLI-Method-run_command]]
+ [[parse|CLI-Method-parse]]
+ [[get|CLI-Method-get]]
+ [[print_usage|CLI-Method-print_usage]]
+ [[print_examples|CLI-Method-print_examples]]
+ [[print_epilog|CLI-Method-print_epilog]]

#### Public Attributes

```fortran
  character(len=:), public, allocatable:: progname      !< Program name.
  character(len=:), public, allocatable:: version       !< Program version.
  character(len=:), public, allocatable:: description   !< Detailed description.
  character(len=:), public, allocatable:: license       !< License description.
  character(len=:), public, allocatable:: authors       !< Authors list.
  character(len=:), public, allocatable:: epilog        !< Epilog message.
  character(len=:), public, allocatable:: m_exclude     !< Mutually exclude other CLA(s group).
  integer(I4P),     public::              error = 0_I4P !< Error traping flag.
```
