We first began with the idea of changing the RealSense firmwar to control recording times and implement an on/off function to preserve power. The second idea was to write a timer on the Jetson board itself, while the third idea was to use an STM board.

It was sometimes hard to hear you. Lots of good visuals in your presentation helped us understand how the RealSense "sees" the world.

main.c includes user-defined functions written from the commands included in Hal. Line 144 includes command RCC_OscInitStruct.PLL.PLLN = 70 which includes pin #70 to initialize the timer throught ehSTM. 

For tx2 firmware
- use ctime to time how long recording should be on
- then send gpio out to stm
- stm receives command from tx2
- stm sends gpio out to carrier -> power io board
- power io board turns off the tx2