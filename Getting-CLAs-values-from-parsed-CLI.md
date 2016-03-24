After the CLI has been parsed, the user is allowed to get any of the defined CLA value. Accordingly to the user-definition, a CLA value can be obtained either by the switch name (for named CLA) or by the CLA position (for positional CLA):
```fortran
call cli%get(switch='-r', val=rval, error=err)
```
or
```fortran
call cli%get(position=1, val=prval, error=err)
```
where _rval_ and _prval_ are two previously defined variables. Currently, the _val_ variable can be only of types _integer_, _real_, _logical_ and _character_. The complete API of _cli%get_ is the following:
```fortran
call cli%get(val, pref, args, group, switch, position, error)
```
where the signature of  _get_ is:
```fortran
class(*),               intent(inout) :: val      !< CLA value.
character(*), optional, intent(in)    :: pref     !< Prefixing string.
character(*), optional, intent(in)    :: args     !< String containing command line arguments.
character(*), optional, intent(in)    :: group    !< Name of group (command) of CLAs.
character(*), optional, intent(in)    :: switch   !< Switch name.
integer(I4P), optional, intent(in)    :: position !< Position of positional CLA.
integer(I4P), optional, intent(out)   :: error    !< Error trapping flag.
```
The dummy arguments should be auto-explicative. Note that the _switch_ passed can be also the abbreviated form if defined differently from the extended one. If no _switch_ neither _position_ is passed an error is arisen. Moreover, the type of the value returned is chosen accordingly to actual _val_ argument passed: inside the _get_ method _val_ is an unlimited polymorphic variable which type is defined only when the user passes the actual _val_ container.

Note that for multiple valued (list) CLA, the _get_ method accept also array _val_:
```fortran
character(*), optional, intent(in)::    pref     !< Prefixing string.
character(*), optional, intent(in)::    switch   !< Switch name.
integer(I4P), optional, intent(in)::    position !< Position of positional CLA.
class(*),               intent(inout):: val(1:)  !< CLA value.
integer(I4P),           intent(out)::   error    !< Error trapping flag.
```
however, the _get_ method is invoked exactly with the same signature of single valued CLA as above: _get_ is a generic, user-friendly method that automatically handles both scalar and array _val_ variables.

### Getting CLA array values with varying length
If you define a CLA having an unknown *a priori* number of arguments, i.e. you define a CLA with `cli%add(nargs='*')` or `cli%add(nargs='+')` (see [[CLI-Method-get_varying]] for more details), you must use the `get_varying` method instead of the `get` one, e.g.
```fortran
use flap

type(command_line_interface) :: cli
integer, allocatable         :: ival(:)
integer, allocatable         :: err

call cli%init(...)
call cli%add(...)
call cli%parse(...)
call cli%get_varying(switch='-i', val=ival, error=err)
```
