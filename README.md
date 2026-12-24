# STM32 Data Logger

I'm new to STM32 and this is my first project with it. I'm building it
to learn embedded C step by step.

**Board:** NUCLEO-F401RE
**Tools:** STM32CubeMX, STM32CubeIDE, C (Python later)

## Goal
Read a sensor, send the readings to my computer over UART,
then save them to a CSV file and graph them.

## Progress
- [x] Blink the LED and Read the button
- [ ] Read the sensor
- [ ] Send readings over UART
- [ ] Save and graph with Python
- [ ] Check readings against a multimeter or thermometer

## What I learned

### Blink the LED and Read the button
- GPIO Pins PA5 & PC13 enabled for LED and button, initial button conditions are checked at a pressed state which is low for the button
- If button is low, LED is toggled on and off with 500ms delay as long as button reads low
- Once released, button shows high and LD2 pin is set low.

### Read the sensor


### Send readings over UART


### Save and graph with Python


### Check readings against a multimeter or thermometer


