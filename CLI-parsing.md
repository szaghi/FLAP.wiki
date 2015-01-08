The complete signature of _parse_ method is the following:
```fortran
  call cli%parse(pref,error)
```
where
```fortran
character(*), optional, intent(IN)::  pref  !< Prefixing string.
integer(I4P),           intent(OUT):: error !< Error trapping flag.
```
The dummy arguments should be auto-explicative. It is worthy of note that when _parse_ method is invoked a consistency-check is performed: in particular it is checked that all named CLAs (the non positional ones having defined the switch name) have a unique switch name in order to avoid ambiguity.

The help messages are print if one of the following issues arise:
- the _help_ CLA is passed;
- the switch name of unknown CLA is passed;
- the number of passed CLAs is less than the required CLAs previously defined.
