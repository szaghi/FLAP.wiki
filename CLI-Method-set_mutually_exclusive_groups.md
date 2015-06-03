#### *set_mutually_exclusive_groups*
Signature

```fortran
call CLI%set_mutually_exclusive_groups(group1,group2)
```

##### Meaning
Set two groups of CLAs (two command) as *mutually-exclusive*, i.e. if one is invoked the other cannot and viceversa. All dummy arguments are required.

##### Dummy arguments
```fortran
character(*), intent(IN):: group1 !< Name of the first grouped CLAs.
character(*), intent(IN):: group2 !< Name of the second grouped CLAs.
```

Note that the two groups (commands) must be defined previously the invocation of this method.

##### Usage
Must be used for setting two groups of CLAs (two commands ) as mutually-exclusive

```fortran
USE Data_Type_Command_Line_Interface
...
type(Type_Command_Line_Interface):: CLI
...
! define CLI
call CLI%init(...)
! define two groups (with direct or direct methods)
...
call CLI%set_mutually_exclusive_groups(group1='commit',group2='init')
...
```

Now, it the CLI is invoked with both `commit` and `init` a (clear) error message is printed to stderr.
