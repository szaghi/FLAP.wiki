#### *print_epilog*
Signature

```fortran
call CLI%print_epilog(pref)
```

##### Meaning
Print the epilogue message of the CLI.

##### Dummy arguments
```fortran
character(*), optional, intent(IN):: pref !< Prefixing string.
```

In general the `print_epilog` method should not be used from the end-user because it is already safely (and automatically) used by the library. However, for taking into account very peculiar circumstances, it is publicly exposed.

##### Usage
Must be used for printing the epilogue message of the CLI

```fortran
USE Data_Type_Command_Line_Interface
...
type(Type_Command_Line_Interface):: CLI
...
! define CLI
call CLI%init(...)
...
! directly print the epilogue message for your obscure aims...
call CLI%print_epilog
...
```

