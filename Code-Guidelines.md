## Code Guidelines ##

### Conventions
* Variables should be in camel case (so use camelCase instead of camel_case).
* Large blocks of variable assignments should have the assignments aligned.
* Split imports between standard library imports and LIVV internal imports.
* Document the input and output of functions by using @param and @return in the docstring for that function.
* Use four spaces as indentation as opposed to tabs


### Tips 
* Each source file containing functions that are called by the main `livv.py` script should have the license header. (There should be a script to fix when this is forgotten in util).
* Global variables should be stored in the module `util.variables`.  When adding new global variables list them in that module with some basic default value so that it is easy for others to see which variables may be used by outside modules.
* When refering to system paths use the `os.sep` variable instead of relying on whichever version of path separator your system uses.
* If you are adding new test cases that should be run by default they should be addded to the xxxTests variable that corresponds to the branch of LIVV you are working on.
