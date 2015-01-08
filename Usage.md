FLAP is a module library.
The main core of FLAP is currently composed by one module, namely  __Data_Type_Command_Line_Interface.f90__, where two derived types are defined:

1. __Type_Command_Line_Argument__;
2. __Type_Command_Line_Interface__.

The first one is a (private) back-end handling CLAs while the latter is the (public) front-end providing all you need to handle your CLI. Three auxiliary modules, __IR_Precision.f90__, __Lib_IO_Misc.f90__ and __Lib_Strings.f90__ are used for minor tasks. Finally, a testing program __flap_test__ is provided showing a basic example of FLAP usage.

| Examples                  | Getting Started     | Advanced topics | Test Driver         | API Documentation                                       |
|---------------------------|---------------------|-----------------|---------------------|---------------------------------------------------------|
| [[A Taste of FLAP|Taste]] | [[Getting-Started]] | [[Dig-deeper]]  | [[Testing-Program]] | [GitHub Pages](http://szaghi.github.io/FLAP/index.html) |
