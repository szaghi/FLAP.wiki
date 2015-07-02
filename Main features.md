FLAP is inspired by the python great module _argparse_, thus many features are taken from it. Here the main features are listed.

* [x] User-friendly methods for building flexible and effective Command Line Interfaces (CLI);
* [x] comprehensive Command Line Arguments (CLA) support:
  * [x] support optional and non optional CLA;
  * [x] support boolean CLA;
  * [x] support positional CLA;
  * [x] support list of allowable values for defined CLA with automatic consistency check;
  * [x] support multiple valued (list of values, aka list-valued) CLA:
    * [x] compiletime sized list, e.g. `nargs='3'`;
    * [x] runtime sized list with at least 1 value, e.g. `nargs='+'`;
    * [x] runtime sized list with any size, even empty, e.g. `nargs='*'`;
  * [x] support mutually exclusive CLAs;
  * [x] self-consistency-check of CLA definition;
  * [x] support fake CLAs input from a string;
  * [x] support fake CLAs input from environment variables;
* [x] comprehensive *command* (group of CLAs) support:
  * [x] support nested subcommands;
  * [x] support mutually exclusive commands;
  * [x] self-consistency-check of command definition;
* [x] automatic generation of help and usage messages;
* [x] consistency-check of whole CLI definition;
* [x] errors trapping for invalid CLI usage;
* [x] POSIX style compliant;
* [x] automatic generation of MAN PAGE using your CLI definition!;
* [x] replicate all the useful features of _argparse_;
* [ ] implement [docopt](https://github.com/docopt/docopt) features.
* [ ] implement [click](http://click.pocoo.org/4/) features.
