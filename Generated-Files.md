If using the FPP generator to author FPPs, these are the generated files.


### The Question Directory

The directory name will be set by the name of the file used to generate the question.

### The `info.json` File

The `info.json` file will only be generated if a matching file doesn't exist, or if `--force-json file_path` is passed.
This is so that a new uuid will not be generated each time the file is run.

### The `server.py` file

The server file specifies which names pass into the student's scope, and which names must pass out of their scope.
The code in the `setup_code` and `prompt_code` regions will be parsed to derive which names enter and exit this scope, and what types they carry.

Parsing of this code can be disabled for an entire batch by the flag `--no-parse`, but it will overwrite any existing `server.py` with the default.
(See the complex example's advanced import regions on how to avoid over-writing.)

### The `tests` Directory

This is filled with the answer, setup code, and test code.
This is where the python autograder automatically looks for the files named `ans.py`, `setup_code.py`, and `test.py`.

These are the files that get generated from their respective special name regions.

## The `metadata` region

The `metadata` special region allows for flags to be passed to the problem generator as a JSON. Any unrecognized flags are written into `metadata.json`. Fields the generator recognizes are:
   - `"noParse": bool` is equivalent to the `--no-parse` command-line argument *(default: `false`)*
   - `"forceGenerateJson": bool` is equivalent to the `--force-json` command-line argument *(default: `false`)*
   - `"blankDelimiter"` allows the user to change the delimiters on blanks (fading). The delimiter cannot use any of `, ', ", or #. The value must be:
     - `string`: A delimiter to use in place of `?`
     - `{ "start": string, "end": string }`: Delimiters used to indicate the start and end of a blank
     - `{ "pattern": regex_string }`: a string regular expression pattern that captures the content of blanks. It must capture exactly one group, and cannot match the empty string.