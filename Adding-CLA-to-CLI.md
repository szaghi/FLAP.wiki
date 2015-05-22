CLA cannot be directly defined and modified: to handle a CLA you must use CLI methods. Adding CLA to CLI is performed through the _add_ method:
```fortran
  call cli%add(pref,group,switch,switch_ab,help,required,positional,position,act,def,nargs,choices,error)
```
where
```fortran
character(*), optional, intent(IN)::  pref       !< Prefixing string.
character(*), optional, intent(IN)::  group      !< Group name.
character(*), optional, intent(IN)::  switch     !< Switch name.
character(*), optional, intent(IN)::  switch_ab  !< Abbreviated switch name.
character(*), optional, intent(IN)::  help       !< Help message describing the CLA.
logical,      optional, intent(IN)::  required   !< Flag for set required argument.
logical,      optional, intent(IN)::  positional !< Flag for checking if CLA is a positional or a named CLA.
integer(I4P), optional, intent(IN)::  position   !< Position of positional CLA.
character(*), optional, intent(IN)::  act        !< CLA value action.
character(*), optional, intent(IN)::  def        !< Default value.
character(*), optional, intent(IN)::  nargs      !< Number of arguments consumed by CLA.
character(*), optional, intent(IN)::  choices    !< List of allowable values for the argument.
integer(I4P),           intent(OUT):: error      !< Error trapping flag.
```
The dummy arguments should be auto-explicative. Note that the _help_ dummy argument is used for printing a pretty help message explaining the CLI usage, thus should be always provided even if CLA is an optional argument. It is also worthy of note that the abbreviated switch is set equal to switch name (if passed) if no otherwise defined. Moreover, one between _switch_ and _position_ must be defined: if _switch_ is defined then a named CLA is initialed, otherwise _position_ must be defined (with _positional=.true._) and a positional CLA is initialized.

The following rules apply:
+ `pref` string is used as prefixing string for any messages on standard out/err;
+ if `required` is set to `.false.` a default value must be defined, even if it is a null string;
+ no matter the type of CLA value is (real, integer, etc...) the definition of default value for an optional CLA must be always a string, e.g. `def='1'` or `def='1.0'`; the actual type casting is performed when the CLA value is gotten by means of the `get` method: the type casting is performed by means of the actual type (and kind) of the variable used for storing CLA value;
+ presently the possible actions of CLA are (all actions definitions are case insensitive):
    + `act=store`, the CLA stores a value that must be passed after the CLA switch for named CLA;
    + `act=store_true`, the CLA stores `.true.`;
    + `act=store_false`, the CLA stores `.false.`;
    + `act=print_help`, the CLA triggers the printing of the help message that is built with the help messages of all defined CLAs and the help message of CLI;
    + `act=print_version`, the CLA triggers the printing the program version; if the version is not defined when the CLI is initialized the message will contain `version unknown`.

When a CLA is added a self-consistency-check is performed, e.g. it is checked if an optional CLA has a default value or if one of _position_ and _switch_ has been passed. In case the self-consistency-check fails an error code is returned and an error message is printed to _stderr_.

Note that _choices_  must be a comma-separated list of allowable values and if it has been specified the passed value is checked to be consistent with this list when the _get_ method is invoked: an error code is returned and if the value is not into the specified range an error message is printed to _stderr_. However the value of CLA is not modified and it is equal to the passed value.
