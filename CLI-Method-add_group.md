#### *add_group*
Signature

```fortran
call CLI%add_group(help,description,exclude,group)
```

##### Meaning
Add a new group of CLAs (command)to CLI. All dummy arguments are optionals except `group`.

##### Dummy arguments
```fortran
character(*), optional, intent(IN):: help        !< Help message.
character(*), optional, intent(IN):: description !< Detailed description.
character(*), optional, intent(IN):: exclude     !< Group name of the mutually exclusive group.
character(*),           intent(IN):: group       !< Name of the grouped CLAs.
```

The default values of them are:

```fortran
help='usage: '
description=''
exclude=''
```
the `examples` array is not allocated by default.

##### Usage
Must be used for add a new group of CLAs (command)to CLI (this is the direct method, an indirect one is embedded into the `add` method)

```fortran
USE Data_Type_Command_Line_Interface
...
type(Type_Command_Line_Interface):: CLI
...
! define CLI
call CLI%init(...)
call CLI%add_group(help="command usage: ",                      &
                   description="command for doing special task",&
                   exclude="second_command",                    &
                   group="first_command")
...
```

In the figure below a visual meaning of each dummy arguments is provided.

![init](./images/CLI-add_group-explained.png)
