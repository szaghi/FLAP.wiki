##### *free*
Signature

```fortran
call CLI%free
```

###### Meaning
Free (destroy) all your defined CLI options.

###### Usage
Must be used when you want your previously defined CLI in order to define a new one:

```fortran
USE Data_Type_Command_Line_Interface
...
type(Type_Command_Line_Interface):: CLI
...
! define CLI
call CLI%init(...)
...
! use CLI
call CLI%parse(...)
...
! free CLI for defining a new one
call CLI%free
call CLI%init(...)
...
```
