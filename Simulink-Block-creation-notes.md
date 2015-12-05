This page contains some tricks (or not so obvious features) needed for creating Blocks in simulink

### Use of popup mask parameters
If you need to use a popup mask parameter (i.e. a dropdown list) in you block you should notice the following thing:

- If **EVALUATE** is set to **TRUE** then the variable associated with the parameter will contain the **INDEX** (1-based) of the selection.
- If **EVALUATE** is set to **FALSE** then the variable associated with the parameter will contain the **ACTUAL VALUE** of the selection.

[Original source](http://www.mathworks.com/matlabcentral/answers/95199-how-can-i-assign-the-actual-value-of-a-selected-popup-to-my-mask-variables-in-simulink-6-6-r2007a)

### Self-modifiable blocks
If you block needs to modify its options (via matlab callbacks associated with a parameter), e.g. when changing the parameters mask depending on another parameter, or when changing the number of input/outputs, be sure to check (on) the "Mask Editor -> Initialization -> Allow library block to modify its contents"

![](https://cloud.githubusercontent.com/assets/2189180/11606884/19fd2f5a-9b32-11e5-9f1e-89347a6df895.png)