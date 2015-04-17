The tree structure of the FLAP project is the following:
```bash
├── CONTRIBUTING.md
├── fobos
├── LICENSE.gpl3.md
├── README.md
└── src
    ├── Data_Type_Command_Line_Interface.f90
    ├── IR_Precision.f90
    └── Test_Driver.f90
```

A minimal manual installation requires the 2 modules `Data_Type_Command_Line_Interface.f90` and `IR_Precision.f90`, that can be manually downloaded from the GitHub repository. However, to download all the available releases and utilities (fobos, license, readme, etc...), it can be convenient to _clone_ whole the project:
```bash
git clone https://github.com/szaghi/FLAP
```
Alternatively, you can directly download a release from GitHub server, see the [[ChangeLog]].

### Requirements
Before the download and compile FLAP you must check the [[requirements|Requirements]].
