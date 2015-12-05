This page contains some tricks (or not so obvious features) needed for creating Blocks in simulink

### Use of a popup mask parameter
If you need to use a popup mask parameter (i.e. a dropdown list) in you block you should notice the following thing:

- If **EVALUATE** is set to **TRUE** then the variable associated with the parameter will contain the **INDEX** (1-based) of the selection.
- If **EVALUATE** is set to **FALSE** then the variable associated with the parameter will contain the **ACTUAL VALUE** of the selection.

[Original source](http://www.mathworks.com/matlabcentral/answers/95199-how-can-i-assign-the-actual-value-of-a-selected-popup-to-my-mask-variables-in-simulink-6-6-r2007a)