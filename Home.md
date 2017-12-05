# **Welcome to the Binverter wiki!**

## Introduction
 Our project "BINVERTER" is a learning game written in VHDL and implemented on an Altera Cyclone IV FPGA board. The object of the game is to advance through 30 levels, manually converting numbers from decimal, hexadecimal, and octal number systems to binary.There are 10 levels assigned to each decimal, hexadecimal, and octal number systems. The player is given three lives at the game's beginning, and loses a life if an incorrectly converted number is entered. If a player loses all three lives before completing level 30, they lose the game and must restart at level 1. 

To implement this game, we wrote code for a finite state machine with 37 distinct states. Inputs for playing include switches 0 through 13 (representing 14 binary bits to use for conversion), switch 14 for entering the input response, switch 15 for entering the game from the reset state, switch 16 for resetting the game to the reset state, and switch 17 for enabling the LCD display. Game outputs are displayed on the FPGA, using the integrated LCD monitor and colored LEDs.

A detailed set of instructions for playing the game can be found in the Appendix. 


60+ hours of labor in total
## Design 

Our project is coded in VHDL and is a finite state machine with 37 distinct states. The finite state machine has a 50 MHz clock, and the states are excited either by cycles of the clock or by a switch input from the player. Each state is encoded with character arrays used by the LCD code to display the current state, including the current level, life count, and number to be converted for that particular level. Each level state is also coded with the required input values to move to the next level. The player input from a switch excites the state machine and references the 14 bit input from switch 13 through 0 to the coded required inputs. If the inputs match the coded requirements for that particular state, a celebratory state is entered, and the state includes a 3 second counter that displays " CONGRATULATIONS! NEXT LEVEL" on the LCD. The state to follow would be the higher adjacent level. If the player's inputs do not match the state's coded requirements, the state excites to a failure state on a 10 second counter, before reentering the previous level state for the player to try again.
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
BINVERTER!
Instruction Sheet
	Hello, and welcome to BINVERTER! The exciting and challenging game where you must convert numbers from decimal, hexadecimal, and octal into binary… OR DIE!!

After programming your Altera Cyclone IV FPGA board with your copy of Binverter, follow these steps to play:

STEP 1: Ensure that switch 17 is in the up position, to enable the read/write function of the LCD.
STEP 2: At this junction, the screen should appear as in the figure below:
 
Flip switch 15 to enter level 1 of the game.
STEP 3: After entering the game, a screen will display the current level, how many lives are left, number system, and number to be converted. 
 
In the figure above, the player is on level 1, has 3 lives, and has to convert from a decimal number system 1 to a binary number system 01.
STEP 4: To input a player’s answer, the player will use switches 13 through 0 to enter binary bits. If the switch is in the up position, the games reads a “1” for that bit, and a “0” if the switch is in the down position. Once the player has entered their binary number using switches 13 through 0, the answer is entered into the game by pressing switch 14 up, then down quickly. If the entered answer is correct, the player will move on to the next level. If the entered answer is incorrect, the player will returned to the failed level to try again, and will lose one life.

## Notes: 
-	If a player loses all 3 lives before completing the game, the player must reset the game and restart from level 1.
-	Levels 1-10 are decimal numbers to be converted to binary
-	Levels 11-20 are hexadecimal numbers to be converted to binary
-	Levels 21-30 are octal numbers to be converted to binary
-	If a player chooses to practice particular number system conversions, pressing key 4 on the FPGA board will jump 
        to level 11 for practice on hexadecimal conversion, and pressing key 3 will jump to level 21 for practice on octal 
        conversion.
-	If the game were to encounter a bug, the player can use switch 16 to reset the game to level 1, and use the keys to jump to a level closest to where the bug was encountered.

