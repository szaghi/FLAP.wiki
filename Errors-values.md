The following is the list of the errors values defined by FLAP:

+ `error = 0 `: no errors occurred;
+ `error = 1 `: an optional CLA has been added without a default value;
+ `error = 2 `: a required CLA cannot exclude others;
+ `error = 3 `: a positional CLA cannot exclude others;
+ `error = 4 `: a named CLA has been added without a switch name;
+ `error = 5 `: a positional CLA has been added without a position;
+ `error = 6 `: a positional CLA has been added without specifying action 'store';
+ `error = 7 `: the CLA value passed is out of the specified choices;
+ `error = 8 `: a required CLA is missing;
+ `error = 9 `: two mutually exclusive CLAs have been passed;
+ `error = 10`: error happens casting CLA value to logical type;
+ `error = 11`: actual CLA is not list-values (multi-valued);
+ `error = 12`: list-values CLA has been passed with insufficient arguments;
+ `error = 13`: unknown CLA (switch name) has been passed;
+ `error = 14`: CLAs group (command) consistency is broken;
+ `error = 15`: two mutually exclusive CLAs group (commands) have been passed;
+ `error = 16`: CLA not found in CLI;
+ `error = 17`: CLAs group (command) not found in CLI;
+ `error = 18`: CLA selection in CLI failing;
+ `error = 19`: insufficient arguments for CLI.
