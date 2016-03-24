To start using FLAP and declaring your CLI, you must import its main module:
```fortran
use flap
```

This module exposes only one object, namely `command_line_interface`.

To start using FLAP you must obviously define a CLI object:

```fortran
type(command_line_interface):: cli
```

Now that you have your CLI declared you can start using it. The API to handle it follows.

### <a name="API"></a>API

The main CLI object, that is the only one you must know, is a *command_line_interface* object. It has all attributes necessary for its internal operations defined as *private*, thus you should not care about them. The interaction with the library is safely performed by means of only the public methods available. However, some useful attributes are public in order to facilitates some minor tasks (e.g. printing authors list).

Essentially, for building up and using a minimal CLI you should follow the 4 steps:

###### 1. declare a CLI variable:
```fortran
type(command_line_interface):: cli
```

###### 2. add one or more CLA definition to the CLI:
```fortran
call cli%add(switch='-o', help='Output file name', def='myfile.md', error=error)
```

###### 3. parse the actually passed command line arguments (optional):
```fortran
call cli%parse(error=error)
```
This step is optional, namely the explicit call to `parse` method is optional: the first time you will call the `get` method the *parsed* status of the CLI is checked and, if necessary, the `parse` method is automatically called inside the `get` method.

###### 4. get parsed values and storing into user-defined variables:
```fortran
call cli%get(switch='-o', val=OutputFilename, error=error)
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
+ [[set_mutually_exclusive_groups|CLI-Method-set_mutually_exclusive_groups ]]
+ [[add|CLI-Method-add]]
+ [[parse|CLI-Method-parse]]
+ [[get|CLI-Method-get]]
+ [[get_varying|CLI-Method-get_varying]]
+ [[is_passed|CLI-Method-is_passed]]
+ [[is_defined_group|CLI-Method-is_defined_group]]
+ [[is_defined|CLI-Method-is_defined]]
+ [[run_command|CLI-Method-run_command]]
+ [[print_usage|CLI-Method-print_usage]]

#### Public Attributes

```fortran
character(len=:), public, allocatable :: progname      !< Program name.
character(len=:), public, allocatable :: version       !< Program version.
character(len=:), public, allocatable :: description   !< Detailed description.
character(len=:), public, allocatable :: license       !< License description.
character(len=:), public, allocatable :: authors       !< Authors list.
character(len=:), public, allocatable :: epilog        !< Epilog message.
character(len=:), public, allocatable :: m_exclude     !< Mutually exclude other CLA(s group).
character(len=:), public, allocatable :: error_message !< Meaningful error message.
integer(I4P),     public              :: error         !< Error traping flag.
```
