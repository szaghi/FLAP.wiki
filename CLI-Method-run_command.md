#### *run_command*
Signature

```fortran
is_run =  CLI%run_command(group)
```

##### Meaning
Inquire if a CLAs group (command) has been actually passed to the CLI.

##### Dummy arguments
```fortran
character(*), intent(IN):: group !< Name of group (command) of CLA.
```

Note that this is a pure function.

##### Usage
Must be used for inquiring if a CLAs group (command) has been actually passed to the CLI

```fortran
USE Data_Type_Command_Line_Interface
...
type(Type_Command_Line_Interface):: CLI
logical::                           is_passed
...
! define CLI
call CLI%init(...)
...
is_passed = CLI%run_command(group='commit')
if (is_passed) then
  ! do your commit stuffs
endif
...
```
