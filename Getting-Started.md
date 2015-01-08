To start using FLAP and declaring your CLI, you must import its main module:
```fortran
...
USE Data_Type_Command_Line_Interface
...

type(Type_Command_Line_Interface):: CLI
```
Now that you have your CLI declared you can start using it. The API to handle it follows.

### <a name="API"></a>API
The main CLI object, that is the only one you must know, is __Type_Command_Line_Interface__
```fortran
type, public:: Type_Command_Line_Interface
  integer(I4P)::                                  Na          = 0_I4P !< Number of CLA.
  integer(I4P)::                                  Na_required = 0_I4P !< Number of command line arguments that CLI requires.
  integer(I4P)::                                  Na_optional = 0_I4P !< Number of command line arguments that are optional for CLI.
  type(Type_Command_Line_Argument), allocatable:: cla(:)              !< CLA list [1:Na].
  character(len=:), allocatable::                 progname            !< Program name.
  character(len=:), allocatable::                 version             !< Program version.
  character(len=:), allocatable::                 help                !< Help message introducing the CLI usage.
  character(len=:), allocatable::                 examples(:)         !< Examples of correct usage.
  logical::                                       disable_hv = .false.!< Disable automatic inserting of 'help' and 'version' CLAs.
  contains
    procedure:: free                                ! Procedure for freeing dynamic memory.
    procedure:: init                                ! Procedure for initializing CLI.
    procedure:: add                                 ! Procedure for adding CLA to CLAs list.
    procedure:: check                               ! Procedure for checking CLAs data consistenc.
    procedure:: passed                              ! Procedure for checking if a CLA has been passed.
    procedure:: parse                               ! Procedure for parsing Command Line Interfaces.
    generic::   get => get_cla_cli,get_cla_list_cli ! Procedure for getting CLA value(s) from CLAs list parsed.
    final::     finalize                            ! Procedure for freeing dynamic memory when finalizing.
    ! operators overloading
    generic:: assignment(=) => assign_cli
    ! private procedures
    procedure,              private:: get_cla_cli
    procedure,              private:: get_cla_list_cli
    procedure, pass(self1), private:: assign_cli
endtype Type_Command_Line_Interface
```
Fews methods are provided within this derived type:

+ _free_ for freeing the CLI memory;
+ _init_ for initializing CLI with user defined help messages;
+ _add_ for adding a CLA to the CLI;
+ _check_ for checking the CLAs definition consistency;
+ _passed_ for checking is a particular CLA has been actually passed;
+ _parse_ for parsing all passed CLAs accordingly to the list previously defined for building up the CLI;
+ _get_ for returning a particular CLA value and storing it into user-defined variable.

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

Optionally you can initialize CLI with custom help messages by means of _init_ method.
