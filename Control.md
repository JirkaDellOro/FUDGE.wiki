# Control 

The class control in FUDGE makes it easier to implement the user-interactions with the application.  
Processes input signals of type number and generates an output signal of the same type.  
Proportional, integral or differential mapping, an amplification factor and a linear damping / delay are used to process the input signal.  

![Control structure](https://github.com/JirkaDellOro/FUDGE/blob/DavidTest/Documentation/Design/Control.svg)

## Control types  
  
### Proportional   
 The output simply follows the scaled and delayed input.
### Integral  
 The output value changes over time with a rate given by the scaled and delayed input. 
### Differential  
 The output value reacts to changes of the scaled input and drops to 0 with given delay, if input remains constant.

# Axis

Handles multiple controls as inputs and creates an output from that.  
Axis calculates the output summing up the inputs and processing the result using its own settings.  

![Axis structure](https://github.com/JirkaDellOro/FUDGE/blob/DavidTest/Documentation/Design/Axis.svg)

# Keyboard controls

The keyboard class collects the keys pressed on the keyboard and saves their status.  
It can be used to assign a value for active and inactive to the status of the buttons.  
This value can serve as an input for the control class. 
