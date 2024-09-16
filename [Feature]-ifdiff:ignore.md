## Usage
The user can instruct the preprocessing to let an if statement of their right-hand-side code be untouched.  
If statements to be ignored must be preceded by a comment containing the ignore_string, which currently is 'ifdiff:ignore'.
The ignore_string can be looked up at:  
`makeConfig.m` --> `config.preprocess_ignorestring`.

The feature can come in handy for debugging or error messages, for example.

#### Example
The following code would be left untouched.
```
function dx = RHS(t,x,p)
if ~isnumeric(t) % ifdiff:ignore
   error('Input *t* must be numeric.');
end
```
The ignore_string must directly follow the line of code containing the if keyword. In particular, it SHOULD NOT be placed after the next line of code as in the following example.
```
function dx = RHS(t,x,p)
if ~isnumeric(t)\n
   error('Input *t* must be numeric.'); % ifdiff:ignore
end
```
The preprocessing would try to replace the if in this example by a ctrlif.


## Developing notes
The string that is detected by the preprocessing (ignore_string) can be changed.
It is specified in  
`makeConfig.m` --> `config.preprocess_ignorestring`.