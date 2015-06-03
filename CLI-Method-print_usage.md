#### *print_usage*
Signature

```fortran
call CLI%print_usage(pref,g)
```

##### Meaning
Print the correct usage of the CLI.

##### Dummy arguments
```fortran
character(*), optional, intent(IN):: pref !< Prefixing string.
integer(I4P), optional, intent(IN):: g    !< Index of group.
```

The `g` argument is intended to be used internally rather than from the final user, because the array of groups (commands) is not publicly accessible. In general the `print_usage` method should not be used from the end-user because it is already safely (and automatically) used by the library. However, for taking into account very peculiar circumstances, it is publicly exposed.

##### Usage
Must be used for printing the correct usage of the CLI

```fortran
USE Data_Type_Command_Line_Interface
...
type(Type_Command_Line_Interface):: CLI
...
! define CLI
call CLI%init(...)
...
! directly print the usage for your obscure aims...
call CLI%print_usage
...
```
