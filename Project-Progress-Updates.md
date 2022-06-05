# Project Progress

In total, there were three proposed low-power methods to implement. We first began with the idea of changing the RealSense firmware to control recording times and implement an on/off function to preserve power. The second idea was to write a timer on the Jetson board itself, however we observed a timer function written into the Nvidia would require more power than allotted per hour during the two-week time window, approximately 30.95 mA. An STM board, with a power draw of 30 mA, was introduced as implemented as a final external timer function to the RealSense.

## Steps: TX2 Firmware, STM Firmware, Interfacing

### TX2 Firmware

The Tx2 firmware is rewritten in the Nvidia Jetsosn program using an Ubuntu UI, and is physically attached to an orbitty carrier board. This configuration is used inside the module. 

The modified firmware communicates with the STM board via a gpio program. The functions are primarily from the HAL Manual, cited in the references. Ctime is used to time how long recording should be on, then the gpio is sent out to the stm. The STM recieves the gpio from the tx2 then sends the gpio out to the carrier, which is a power IO board provided by the staff. The power IO board is then turned off by the Tx2.

It was sometimes hard to hear you. Lots of good visuals in your presentation helped us understand how the RealSense "sees" the world.

## STM32 Board
The STM is a 30mA power draw board with a capcity sufficiently low to last a duration. The board uses pin PD9 to connect with an external power-source and connects with an engineered carrier board, shown by this image:


main.c includes user-defined functions written from the commands included in Hal. Line 144 includes command RCC_OscInitStruct.PLL.PLLN = 70 which includes pin #70 to initialize the timer through the STM. 

The pins that were modified include those labelled under ASG003 and part name Orbitty, under files gpio_pq4_pi4, can_gpio2_paa2, gpio_mdm7_py6, and gpio_mdm1_py0 with are connected with pins H13, G14, A22, and A23, respectively. The voltage level is 3.3 with each pin, respectively, and the header-pin number is P4-7, P4-8, P4-9, and P4-10 for each pin, respectively. The identical voltage amount indicate the pins are used for similar functions, and all interrelate in the timer implementation. 

The pins are all used as general purpose inputs/outputs to connect the STM with the Tx2 in order to implement timers that would control the recording of the RealSense. Once the user embeds functions into the STM IDE, the functions will be able to be implemented through the control functions of the orbitty. 



Once the user embeds functions into the STM IDE, the ide can communicate with the Nvidia Jetson via a power I/O board used as an orbitty for the STM32. The only pin on the STM required for the low-power mode is the PD9 pin located on the bottom right hand side of the STM, as shown by the arrow drawn on the picture below:
![PD9](https://user-images.githubusercontent.com/89044922/171066872-c7e7ef01-e223-4038-a7ca-2573c575c98f.jpg)



the board communicates with the function to time the RealSense via the programs for the RealSense. The cube ide is used to change the recording duration of the real sense. 
Be sure to read the diagram of the STM32 board to initialize on the proper pins. 
The board is added to the PD9 pin as a proper GPIO to initialize the firmware to start the timers of the STM. 

# Malfunctions
Initially, the wrong pin was used to define the function of the STM and the functions of the code were not able to be tested. However, the function calls were able to be observed only after testing it via a breadboard and LED:
![breadboard](https://user-images.githubusercontent.com/89044922/171067035-b4ebaa2e-16c0-4619-a38a-21994ca0f0b3.jpg)

Additionally, the carrier baord esigned for the STM had a malfunctioning MOSFET which was set to the wrong mode and would not connect the TP12 and TP3 pins. These pins were important in powering the board. The connections of the carrier are highlighted in red:
<img width="517" alt="orbitty errors" src="https://user-images.githubusercontent.com/89044922/172036362-dd226a57-2c5f-4757-ac3a-a5e0128f6bb7.png">

Be sure to look at the wiring stm manual!
![breadboard](https://user-images.githubusercontent.com/89044922/170846761-4a800899-c6d7-4e4d-806d-bc0cab6473c4.jpg)
![manual](https://user-images.githubusercontent.com/89044922/170846764-7ff9e3d7-83d1-407a-9228-9710a1f8b96b.jpg)



## Project Directions

Current project direction:

1. Tx2 sends sleep signal to STM32
2. STM32 turns of entire system
3. STM32 wakes up entire system after set amount of time
4. Tx2 records for certain time and sends sleep signal to STM32 again

internal and external information

 program was able to run The program was only observable after the pin PD9 was properly initialized along with the wiring connecting the STM board with the breadboard.
A new external wire was soldered onto the input pin of the power I/O board and will be used as the new power supply for the carrier board. The input and output to the GPIOs is currently working, and so far connecting the PowerIO board and connecting the Tx2 via new gpio code is what is left. The process of finding an orbitty is currently underway. A new capacitor was soldered onto the old power I/o board because an older one was removed. 

Initially, the pin was connected to another GPIO which did not permit the program to run its timer functions. Once the program GPIO was tested with a breadboard, an led, and a resistor, the proper GPIO was able to be properly identified and the program ran as expected. The functions were able to be properly initialized and the timers will be tested soon.

# References
[STM32G0 HAL Layer documentation](https://drive.google.com/file/d/1hcKkOyquUUFsUSfPGr3paL8llkbvs7I4/view?usp=sharing)

[STM32G0 MCU Reference Manual](https://drive.google.com/file/d/1D-xi0UJZoFb36BAIgmKhAljadXhTq_ri/view?usp=sharing)