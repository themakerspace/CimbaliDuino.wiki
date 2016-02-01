**Pull Shot:**

On right hand button push the group head solenoid is to be activated and the pump turned on to push water through the group head. When the button is pushed again the group head must switch off. If the button is held for 5 secs it will activate the volumetric option and run until 60ml's has passed through the flow meter.

Counting of the shot time is also to be sent to the display regardless of which button push is selected.

Would also like a pre-infusion option (with time duration set in the Menu Display interface). This feature will allow for a soft flow of water through the group head for a specified amount of time before the pump is engaged to full pressure.

**Boiler Fill:**

The boiler fill probe is to monitor the boiler level and on dropping below a certain level then calls for water from the pump. However it can't pull water to fill the boiler while the group head button is active and pulling a shot as this effects the flow rate to the group head.

**Boiler Temp:**

The boiler temp will be monitored and set to switch off at the desired temp. However it's to employ a PID control element, meaning that it will actually switch off at a lower temp as the element still has heat in it and then switch on again for a moment to then heat the element again before reaching the desired temp and then once at the desired temp then keep switching the boiler on and off to maintain the desired temp. Russell has found PID control Arduino code for this.

Boiler Temp is also to be sent to the LCD display.

**Buttons:**

There's a left and right button which have LED circles. The left LED is red and the right one is white.

When the machine is turned on the red button is to pulse while heating up and flash faster and faster until the boiler temp reaches the desired temp and then remain solid.

When the left had button is held in for 5 secs it will activate the LCD screen menu options and then additional pushes will scroll through the menu options.

When the right button is pushed it will activate the group head and pulse every second while the group head is active and then return to solid once the shot has been pulled. If held in for 5 secs it will then activate the volumetric option which will then count the ml of coffee passes through the flow meter and then shutoff after 60ml's. It will also blink everything sec to show that it's active.

**Menu Display:**

On start up the display is to display a welcome message.

Once the machine is on it to then display Boiler Temp on the left and the actual temp on the line below and on the right hand side of the LCD it's to display shot time and then underneath that the time of the shot.

When the left button is pushed momentarily it will then cycle to a 2nd display that shows number of shots pulled on the machine. It will only counts a shot if the shot has been pulled for more than 5 secs (so that group head flushes aren't counted).

**Menu Options:**

Boiler Temp - The boiler temperature is to be able to be set in the menu option.

Pre-infusion - Setting to determine the timeframe of the soft infusion before the pump is fully activated



**Pin Outs:**

Outputs

Lcd 
Pump run
Fill sol 
Group head sol
Left button output
Right button output 
Boiler relay

Inputs

Flow meter
Left button 
Right button
Temp analog
Boiler fill probe analog 
