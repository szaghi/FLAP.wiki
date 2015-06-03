#### *get*
Signature

```fortran
call CLI%get(pref,group,switch,position,error,val)
```

##### Meaning
Get (retrieve) CLA (single or list) value(s) from CLAs values previously parsed.

##### Dummy arguments
```fortran
character(*), optional, intent(IN)::    pref     !< Prefixing string.
character(*), optional, intent(IN)::    group    !< Name of group (command) of CLAs.
character(*), optional, intent(IN)::    switch   !< Switch name.
integer(I4P), optional, intent(IN)::    position !< Position of positional CLA.
integer(I4P), optional, intent(OUT)::   error    !< Error trapping flag.
class(*),               intent(INOUT):: val      !< CLA value.
```

Note that for list values (array) CLA the dummy argument `val` is not a scalar, but an assumed shape array.

Note that the CLA value is retrieved by means of an unlimited polymorphic class, thus the following types are the only presently supported:

+ reals, of any kind;
+ integers, of any kind;
+ strings;
+ logical, of the default kind.

The following rules apply:

+ if no `group` is passed it assumed that the CLA belongs to the default (not named) one (group number 0);
+ if `switch` name is passed, the eventual `position` passed is not used; `switch` is checked with both `switch` and `switch_ab` definitions;
+ `position` must be passed for positional CLA;
+ `val` can be either a scalar (as above listed) or an array (not listed for the sake of brevity);
+ for optional (not required) CLA, the default value is used if the CLA has not been passed;
+ for environmental CLA, the value is computed by the following steps (in order):
  + check if it is directly passed to the CLI and, in case, use this value;
  + if it is not directly passed to the CLI check if it is defined into the environment (by means of the environment variable name specified by the `add` method) and, in case, use this value;
  + if it is not directly passed and the evinroment does not defined it, use the eventual default value (specified by the `add` method).

##### Usage
Must be used for getting (retrieving) a CLA value

```fortran
USE Data_Type_Command_Line_Interface
...
type(Type_Command_Line_Interface):: CLI
character(500)::                    commit_message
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
             val=commit_message,&
             error=error)
if (error/=0) then
  stop
else
  print "(A)", commit_message
endif
...
```

For trapping errors the dummy argument `error` can be used. The complete errors values are listed in [[Errors-values]].
