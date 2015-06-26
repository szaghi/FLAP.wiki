#### *init*
Signature

```fortran
call CLI%init(progname,version,help,description,license,authors,examples,epilog,disable_hv)
```

##### Meaning
Initialize your CLI. All dummy arguments are optionals.

##### Dummy arguments
```fortran
character(*), optional, intent(IN):: progname     !< Program name.
character(*), optional, intent(IN):: version      !< Program version.
character(*), optional, intent(IN):: help         !< Help message introducing the CLI usage.
character(*), optional, intent(IN):: description  !< Detailed description message introducing the program.
character(*), optional, intent(IN):: license      !< License description.
character(*), optional, intent(IN):: authors      !< Authors list.
character(*), optional, intent(IN):: examples(1:) !< Examples of correct usage.
character(*), optional, intent(IN):: epilog       !< Epilog message.
logical,      optional, intent(IN):: disable_hv   !< Disable automatic inserting of 'help' and 'version' CLAs.
```

The default values of them are:

```fortran
progname='program'
version='unknown'
help='usage: '
description=''
license=''
authors=''
epilog=''
disable_hv=.false.
```
the `examples` array is not allocated by default.

##### Usage
Must be used for initializing CLI

```fortran
USE Data_Type_Command_Line_Interface
...
type(Type_Command_Line_Interface):: CLI
...
! define CLI
call CLI%init(progname="My Program",                       &
              version="1.2.3",                             &
              help="to be used as:",                       &
              description="Just a toy example, do nothing",&
              license="MIT",                               &
              authors"Jhon and Joane Doe",                 &
              examples=["toygo -h       ",                 &
                        "toygo --version"],                &
              epilog="Good bye"
              disable_hv=.false.)
...
```

All dummy arguments are optionals, but the *init* must be always invoked before using the CLI object for safe initializing CLI attributes.

In the figure below a visual meaning of each dummy arguments is provided.

![init](./images/CLI-init-explained.png)

The following attributes are public, the user is allowed to directly use them:

```fortran
character(len=:), public, allocatable:: progname      !< Program name.
character(len=:), public, allocatable:: version       !< Program version.
character(len=:), public, allocatable:: description   !< Detailed description.
character(len=:), public, allocatable:: license       !< License description.
character(len=:), public, allocatable:: authors       !< Authors list.
character(len=:), public, allocatable:: epilog        !< Epilog message.
character(len=:), public, allocatable:: m_exclude     !< Mutually exclude other CLA(s group).
integer(I4P),     public::              error = 0_I4P !< Error traping flag.
```