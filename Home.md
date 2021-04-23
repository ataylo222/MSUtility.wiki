The MSutility plugin is a Mid Side plugin which accepts both audio and Mid Side inputs and also allows the user to select between audio and Mid Side outputs. To add extra flexibility to this plugin a stereo widener control has been added. This allows the user a greater degree of control over the output of the signal if any Mid Side options are chosen. 

There are unfortunately no extra features added to this plugin. One idea would of been to add a linear reverb to compliment the features of the Mid Side processing. 

There are also a number of bugs featured within the code which stops the plugin from operating. There are a number of variables which are uninitiated which means they cannot be identified by the Audio Processor. These variables are: StereoWidth, InputSelection and OutputSelection. 
Other issues include the if statements which allow for the selection of which input or output the user selects on the interface. Any number higher than 0 that is input results in an error meaning that the selection of either Mid Side input or output on the interface does not activate any change as the code is defunct.
Half way through the processBlock() section of the code the channelData L and R begin to error as well, resulting in these settings not being implemented when selected on the user interface.

If this work was to be continued a far greater knowledge of C++ coding would be required to first fix the errors, and secondly create a custom user interface. As mentioned an extra feature was required in the brief but was not implemented, so this would also be of priority.  

 