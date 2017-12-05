Welcome to the Binverter wiki!

Introduction
 Our project "BINVERTER" is a learning game written in VHDL and implemented on an Altera Cyclone IV FPGA board. The object of the game is to advance through 30 levels, manually converting numbers from decimal, hexadecimal, and octal number systems to binary.There are 10 levels assigned to each decimal, hexadecimal, and octal number systems. The player is given three lives at the game's beginning, and loses a life if an incorrectly converted number is entered. If a player loses all three lives before completing level 30, they lose the game and must restart at level 1. 

To implement this game, we wrote code for a finite state machine with 37 distinct states. Inputs for playing include switches 0 through 13 (representing 14 binary bits to use for conversion), switch 14 for entering the input response, switch 15 for entering the game from the reset state, switch 16 for resetting the game to the reset state, and switch 17 for enabling the LCD display. Game outputs are displayed on the FPGA, using the integrated LCD monitor and colored LEDs.

A detailed set of instructions for playing the game can be found in the Appendix. 


56 hours of labor in total
Design 
Explain your design - Include a top level block diagram
Separate hardware blocks into different sections (or pages)
Contributions
Names: Have a separate section (or page) for each group member and clearly explain your contribution to the project
Known Issues (if any)
Issues: Highlight any known issues you may have or bugs that you were unable to resolve 
Possible Solutions: For each of the issues, try to identify a possible solution
Intellectual Property
IP: What is your IP in all of your code? Highlight the code that you have written from scratch
Merits: Identify code/help you received from another student in the class. Mention the student's first and last name. 
Conclusion
Overall view of the project
References
Include any and all references to code you have used from online, and any links that you may have referenced through the project

