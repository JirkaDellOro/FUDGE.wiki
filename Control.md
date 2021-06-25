# Control 

The class Control in FUDGE makes it easier to implement the user-interactions with the application.  
Processes input signals of type number and generates an output signal of the same type.  
Proportional, integral or differential mapping, an amplification factor and a linear damping / delay are used to process the input signal.  

![Control structure](https://github.com/JirkaDellOro/FUDGE/blob/DavidTest/Documentation/Design/Control.svg)

## Control types  
### Input

 Input from a control unit is only understood as being on or off from the computer,  
 if a key is pressed, the software gets the value 1 or the value 0 if the key is not pressed.  
 The input can be changed in advance if you would get different values on different inputs

 An example of an input that can have a negative value:
![Input](https://github.com/JirkaDellOro/FUDGE/blob/DavidTest/Documentation/Design/Control_Input.svg)

### Proportional   
 The output simply follows the scaled and delayed input.  
 Output of the controller of the example. Red without changes, blue with the skailing of 2 and green with a delay of 1 sec (1000ms).
![Proporional](https://github.com/JirkaDellOro/FUDGE/blob/DavidTest/Documentation/Design/Control_PROPORTIONAL.svg)
### Integral  
 The output value changes over time with a rate given by the scaled and delayed input.  
Output of the controller of the example. Red without changes, blue with a skail of 0.25 and green with a delay of 1 sec (1000ms).
![Integral](https://github.com/JirkaDellOro/FUDGE/blob/DavidTest/Documentation/Design/Control_INTEGRAL.svg)
### Differential  
 The output value reacts to changes of the scaled input and drops to 0 with given delay, if input remains constant.  
Output of the controller of the example. Red without changes, blue with the skailing of 2 and green with a delay of 1 sec (1000ms).
![Differential](https://github.com/JirkaDellOro/FUDGE/blob/DavidTest/Documentation/Design/Control_DIFFERENTIAL.svg)
# Axis

Handles multiple controls as inputs and creates an output from that.  
Axis calculates the output summing up the inputs and processing the result using its own settings.  

![Axis structure](https://github.com/JirkaDellOro/FUDGE/blob/DavidTest/Documentation/Design/Axis.svg)

Axis can be used to process other input devices such as just a keyboard,  
by using the controllers as axes of input, even a joystick or something similar can be used as input

# Keyboard controls

The keyboard class collects the keys pressed on the keyboard and saves their status.  
It can be used to assign a value for active and inactive to the status of the buttons.  
This value can serve as an input for the control class. 
