#### *defined*
Signature

```fortran
is_defined =  CLI%defined(group,switch)
```

##### Meaning
Inquire if a CLA has been defined into the CLI.

##### Dummy arguments
```fortran
character(*), optional, intent(IN):: group  !< Name of group (command) of CLAs.
character(*),           intent(IN):: switch !< Switch name.
```

Note that this is a pure function.

The following rules apply:

+ if no `group` is passed it assumed that the CLA belongs to the default (not named) one (group number 0);
+ `switch` is check with both `switch` and `switch_ab` definitions;
+ presently it is not possible to inquire the definition of positional CLA.

##### Usage
Must be used for inquiring if a CLA has been defined into the CLI

```fortran
USE Data_Type_Command_Line_Interface
...
type(Type_Command_Line_Interface):: CLI
logical::                           is_defined
...
! define CLI
call CLI%init(...)
...
is_defined = CLI%defined(group='commit',switch='-m')
if (is_defined) then
  ! do your job with commit command message, e.g. check if it has been actually passed...
endif
...
```
