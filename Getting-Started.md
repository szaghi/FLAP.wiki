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

The main CLI object, that is the only one you must know, is a __Type_Command_Line_Interface__ object. It has all attributes defined as *private*, thus you should not care about them. The interaction with the library is safely performed by means of only the public methods that are:

+ *free*, completely free CLI memory;
+ *init*, initialize CLI;
+ *add_group*, add group of CLAs, i.e. add command;
+ *add*, add CLA;
+ *passed*, inquire if CLA has been passed;
+ *defined_group*, inquire if group of CLAs has been defined;
+ *defined*, inquire if CLA has been defined;
+ *set_mutually_exclusive_groups*, set two group of CLAs as mutually exclusive;
+ *run_command*, inquire if group of CLAs has been *run*, e.g. called;
+ *parse*, parse the Command Line Interfaces;
+ *get*, retrieve CLA value(s);
+ *print_usage*, print correct usage of CLI;
+ *print_examples*, print examples (if any) of correct usage of CLI;
+ *print_epilog*, print epilogue message, if any.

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
the following are the complete APIs of all CLI methods

##### *free*
Signature

```fortran
call CLI%free
```

###### Meaning
Free (destroy) all your defined CLI options.

##### *init*
Signature

```fortran
call CLI%init(progname,version,help,description,license,authors,examples,epilog,disable_hv)
```

###### Meaning
Initialize your CLI. All dummy arguments are optionals.

###### Dummy arguments
```fortran
character(*), optional, intent(IN):: progname     !< Program name.
character(*), optional, intent(IN):: version      !< Program version.
character(*), optional, intent(IN):: help         !< Help message introducing the CLI usage.
character(*), optional, intent(IN):: description  !< Detailed description message introducing the program.
character(*), optional, intent(IN):: license      !< License description.
character(*), optional, intent(IN):: authors      !< Authors list.
character(*), optional, intent(IN):: examples(1:) !< Examples of correct usage.
character(*), optional, intent(IN):: epilog       !< Epilog message.
logical,      optional, intent(IN):: disable_hv   !< Disable automatic inserting of 'help' and 'version' CLAs.
```

##### *add_group*
Signature

```fortran

```

##### *add*
Signature

```fortran

```

##### *passed*
Signature

```fortran

```

##### *defined_group*
Signature

```fortran

```

##### *defined*
Signature

```fortran

```

##### *set_mutually_exclusive_groups*
Signature

```fortran

```

##### *run_command*
Signature

```fortran

```

##### *parse*
Signature

```fortran

```

##### *get*
Signature

```fortran

```

##### *print_usage*
Signature

```fortran

```

##### *print_examples*
Signature

```fortran

```

##### *print_epilog*
Signature

```fortran

```

