#### *parse*
Signature

```fortran
call CLI%parse(pref,args,error)
```

##### Meaning
Parse Command Line Interfaces. All dummy arguments are optional.

##### Dummy arguments
```fortran
character(*), optional, intent(IN)::  pref  !< Prefixing string.
character(*), optional, intent(IN)::  args  !< String containing command line arguments.
integer(I4P), optional, intent(OUT):: error !< Error trapping flag.
```

If the *args* argument is passed the command line arguments are taken from it and not from the actual program CLI invocation.

##### Usage
Must be used for parsing the arguments values passed to the program CLI invocation. Note that all the values are saved as strings during this phase (all leading and trailing white spaces are removed from the values): the casting to the user-actual-type is done from the `get` method. During this parsing the default (or environmental values) are *flushed* to the arguments values if necessary.

```fortran
USE Data_Type_Command_Line_Interface
...
type(Type_Command_Line_Interface):: CLI
integer::                           error
...
! define CLI
call CLI%init(...)
...
! parsing the arguments values
call CLI%parse(error=error) ; if (error/=0) stop
...
```

For trapping errors the dummy argument `error` can be used. The complete errors values are listed in [[Errors-values]].
