#### *defined_group*
Signature

```fortran
is_defined =  CLI%defined_group(g,group)
```

##### Meaning
Inquire if a CLAs group (command) has been defined into the CLI.

##### Dummy arguments
```fortran
integer(I4P), optional, intent(OUT):: g     !< Index of group.
character(*),           intent(IN)::  group !< Name of group (command) of CLA.
```

Note that this is not a pure function, it has a side effect: the optional argument `g`, if passed, returns the number of the group (command) named `group`. Such a feature is intended to be used internally rather than from the final user, because the array of groups (commands) is not publicly accessible.

##### Usage
Must be used for inquiring if a CLAs group (command) has been defined into the CLI

```fortran
USE Data_Type_Command_Line_Interface
...
type(Type_Command_Line_Interface):: CLI
logical::                           is_defined
...
! define CLI
call CLI%init(...)
...
is_defined = CLI%defined_group(group='commit')
if (is_defined) then
  ! do your job with commit command, e.g. check if it has been actually passed...
endif
...
```
