### 1. How do I create manpages using FLAP?

After initializing and constructing a command line interface object, call the `save_man_page` method. For example:

```fortran
program MY_PROGRAM
  USE IR_Precision                    , only: I4P                         ! Integers and reals precision definition.
  USE Data_Type_Command_Line_Interface, only: Type_Command_Line_Interface ! Definition of Type_Command_Line_Interface.
  implicit none
  integer(I4P) :: error
  type(Type_Command_Line_Interface) :: cli
  ! initialize and construct your CLI with the Type_Command_Line_Interface methods
  ! do other things
  call cli%save_man_page(error=error,man_file='MY_PROGRAM.1')
  ! ...
end program
```