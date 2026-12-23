# EV_Hybrid_Interface
I made a prototype of an EV's interface for asking for start generator when battery is low. I used STM32 bluepill (STM32F103C8T6) as the microcontroller.
It reads battery percentage and wake when it is 30%.
Asks the user to start the generator.
If 'yes' checks for fuel. If the fuel level is above 10% of the tank microcontroller sends pulses to start the generator. They are separated with 3 seconds. MCU reads the current sensor value from the generator and decides whether it properly started or not.
MCU sends three separate pulses and if the generator was unable to start it shows a message and go to sleep.
If the MCU was able to read a current sensor value greater than threshold it shows relevant message.
If fuel level is lower than 10% MCU sends a message and then go to .
If the user chose 'no' the MCU go to sleep.
If neither button was pressed the generator will automatically starts after battery level below 30%.
