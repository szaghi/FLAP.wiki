#### *print_usage*
Signature

```fortran
call cli%print_usage(pref)
```

##### Meaning
Print the correct usage of the CLI.

##### Dummy arguments
```fortran
character(*), optional, intent(in) :: pref !< Prefixing string.
```

In general the `print_usage` method should not be used from the end-user because it is already safely (and automatically) used by the library. However, for taking into account very peculiar circumstances, it is publicly exposed.

##### Usage
Must be used for printing the correct usage of the CLI

```fortran
use flap
...
type(command_line_interface):: cli

call cli%init(...)
call cli%add(...)

! directly print the usage for your obscure aims...
call cli%print_usage
```
