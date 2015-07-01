#### *get_varying*
Signature

```fortran
call CLI%get_varying(pref, group, switch, position, error, val)
```

##### Meaning
Get (retrieve) CLA list value(s) with varying list-size from CLAs values previously parsed.

##### Dummy arguments
```fortran
character(*), optional, intent(IN)::  pref     !< Prefixing string.
character(*), optional, intent(IN)::  group    !< Name of group (command) of CLAs.
character(*), optional, intent(IN)::  switch   !< Switch name.
integer(I4P), optional, intent(IN)::  position !< Position of positional CLA.
integer(I4P), optional, intent(OUT):: error    !< Error trapping flag.
class(*), allocatable,  intent(OUT):: val      !< CLA value.
```

Note that the dummy argument `val` is an allocatable array with `intent(OUT)` attribute, thus it is deallocated entering into the procedure.

Note that the CLA value is retrieved by means of an unlimited polymorphic class, thus the following types are the only presently supported:

+ reals, of any kind;
+ integers, of any kind;
+ strings;
+ logical, of the default kind.

The following rules apply:

+ if no `group` is passed it assumed that the CLA belongs to the default (not named) one (group number 0);
+ if `switch` name is passed, the eventual `position` passed is not used; `switch` is checked with both `switch` and `switch_ab` definitions;
+ `position` must be passed for positional CLA;
+ for optional (not required) CLA, the default value is used if the CLA has not been passed;
+ the CLA attribute `choiches` cannot be applied.

##### Usage
Must be used for getting (retrieving) a CLA value

```fortran
USE Data_Type_Command_Line_Interface
...
type(Type_Command_Line_Interface):: CLI
character(500), allocatable::       mylist(:)
integer::                           error
...
! define and parse CLI
call CLI%init(...)
...
call CLI%parse(...)
...
! getting the actual CLAs value
call CLI%get(group='commit',&
             switch='-m',   &
             val=mylist,    &
             error=error)
if (error/=0) then
  stop
else
  print "(A)", "My list"
  do l=1, size(mylist)
    print "(A)", mylist(l)
  enddo
endif
...
```

For trapping errors the dummy argument `error` can be used. The complete errors values are listed in [[Errors-values]].
