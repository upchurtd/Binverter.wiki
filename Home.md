# **Welcome to the Binverter wiki!**

## Introduction
Our project "BINVERTER" is a learning game written in VHDL and implemented on an Altera Cyclone IV FPGA board. The object of the game is to advance through 30 levels, manually converting numbers from decimal, hexadecimal, and octal number systems to binary. There are 10 levels assigned to each system – decimal, hexadecimal, and octal. The player is given three lives at the game's beginning, and loses a life if an incorrectly converted number is entered. If a player loses all three lives before completing level 30, they lose the game and must restart at level 1. 

To implement this game, we wrote code for a finite state machine with 37 distinct states. Inputs for playing include switches 0 through 13 (representing 14 binary bits to use for conversion), switch 14 for entering the input response, switch 15 for entering the game from the reset state, switch 16 for resetting the game to the reset state, and switch 17 for enabling the LCD display. Game outputs are displayed on the FPGA, using the integrated LCD monitor and colored LEDs.

A detailed set of instructions for playing the game can be found in the Appendix at the end of this page.

## Design 

Our project is coded in VHDL and is a finite state machine with 37 distinct states. The finite state machine has a 50 MHz clock, and the states are excited either by cycles of the clock or by an asynchronous switch input from the player. Each state is encoded with character arrays used by the LCD code to display the current state, including the current level, life count, and number to be converted for that particular level. Each level state is also coded with the required input values to move to the next level. The player input from a switch excites the state machine and compares the 14 bit input from switch 13 through 0 to the coded required inputs to check for accuracy. If the inputs match the coded requirements for that particular state, a celebratory state is entered, and the state includes a 3 second counter that displays "CONGRATULATIONS! NEXT LEVEL" on the LCD. The machine then progresses to the logical next level. If the player's inputs do not match the state's coded requirements, the state excites to a failure state on a 10 second counter, before reentering the previous level state for the player to try again. The game makes use of an integer flag to track the lives, and this flag helps indicate which character array is written to the LCD. The integer counter is also encoded so that once it reaches 0, it takes the game to a "game-lost" state before resetting the game. The game is completed by cycling through all 30 level-states and by reaching the "game won" state.

The state machine and counters used in our VHDL code are our original work, and we adapted this original code into a piece of code written by Gerry O'Brien, whose original purpose was to display distinct LCD messages dependent on combinational logic with switches. Although our final code involves a highly modified version, we originally took the code from his website. We have included in our final repository a copy of our code, with highlighted sections indicating which pieces are our intellectual property, and which are Mr. O'Brien's.

We have included a general representation of this design as a block diagram, which can be found within this git repository. We have included a link below. Note that the design is not all-encompassing, meaning that we only included entities relative to the core game, and we excluded the parts of the FSM related to LCD read/write operations. As well, we have chosen to leave out the inputs/outputs of each state and transition to make the diagram easier to read.
- https://github.com/upchurtd/Binverter/blob/master/Binverter/Binverter%20Block%20Diagram.pdf

## Contributions
We worked as a team throughout the entirety of the project, with meetings on campus twice a week. In total, we contributed 60 hours to the project design and implementation. We shared the responsibility of code troubleshooting and research. Tyler had the main role of writing the code, while Evan was responsible for gameplay design and layout, and we shared the more tedious code-writing. Of course, Gerry O'Brien contributed to our code as well by writing the LCD function source code used in our project.

## Known Issues
- Solved Issues
  - At one point in the project, if the user were to enter an incorrect guess, they would be taken to a fail state where the machine would decrease their number of lives by one. The FSM reads the program at such a high rate that it would immediately deduct all the lives simultaneously (while it was supposed to be waiting for a 10 second delay of light flashing) and it would falsely take the user to the final loss state. We fixed this error by adding an intermediate loss state in our machine whose sole purpose was to decrease the number of lives by one, and then transition to the actual fail state where the machine would wait for 10 seconds and continuously flash the red failure lights.
  - At times, our FSM would revert to a state outside of our defined domain of states. After checking multiple different possibilities, we were finally able to determine that this issue was being caused by our current level flag taking on values outside of the specified domain of [1,30]. In order to fix this error, we initialized the current level flag in a similar fashion to our FSM, instead of as an integer, as we had it before. This allowed us to isolate this issue to a bugged state instead of having the FSM flash null values onto the LCD.

- Unsolved Issues
  - We have one recurring bug in our code that we believe is related to inherent issues with default asynchronous resets on the FSM, as detailed by a user on the forum "Xilinx.com" (found here: https://forums.xilinx.com/t5/Synthesis/Bad-reset-behaviour-with-One-Hot-encoded-FSM-s/td-p/176430). We have several asynchronous aspects to our design, such as the FSM changing states based on flipping a switch to enter a user's binary conversion guess. 
    - One possible solution we have determined that would solve this issue is utilizing flip flops in order to store the state of the enter guess switch. That way, we could have the machine check for an entered guess every one or two seconds, instead of constantly waiting for the switch to be flipped. This would allow us to get rid of the asynchronous aspect of the design, and hopefully stop the program from moving into a null state where the only remedy is to reset the entire game.
    - For demonstration and game-navigation purposes, we encoded keys 3 and 2 to jump to specific states. At any point in the game, a player can use keys 3 and 2 to jump to level 11 and level 21, respectively. If a bug is encountered, a player can use these keys to jump to the nearest level that the bug occurred. The player can also use the keys to practice specific number systems, such as decimal, octal, or hexadecimal. These keys are also helpful for demonstration purposes, allowing the presenters to showcase the entire project without tediously completing all the levels.

## Intellectual Property
As we have discussed previously, we utilized code from Gerry O’Brien’s website in order to get a functional LCD. He created a sort of FSM that writes to the LCD screen, so we simply took our previously-written FSM and inserted it into his code to get it to work. We modified the entity of the project to initialize the switches, buttons, and LEDs that we used for input and output. As well, we modified the architecture of the project to initialize our FSM levels and the character strings that we used to output information about each state to the LCD screen. We included a section for initializing each character string for each state, where we hard-coded ASCII-encoded messages to appear to the player. We inserted the core structure of the game (our FSM) into one of Gerry's processes so we could enable the use of the LCD. Our project works as a standalone if we utilize 7-segment displays, but we decided to incorporate Gerry's code for a more sophisticated player interface.

We have included a pdf file in our repository that highlights our intellectual property. The link can be found below.

https://github.com/upchurtd/Binverter/blob/master/Binverter/Binverter%20Intellectual%20Property.pdf


## Conclusion
In conclusion, our project BINVERTER! required a lot of time, effort, and research to complete. We used an iterative approach to this project, where we first implemented a general architecture and improved upon it to achieve the finished product. The original version of the game used 7-segment displays to communicate information to the user, and we were not capable of generating messages. Our final version uses the LCD integrated into the FPGA to display level states as well as instructions, game specifications, and other miscellaneous messages.

## References
Referenced a forum to troubleshoot FSM null states
- gszakacs. (2011, 09 09). Bad reset behaviour with One-Hot encoded FSM's. Retrieved from Xilinx: https://forums.xilinx.com/t5/Synthesis/Bad-reset-behaviour-with-One-Hot-encoded-FSM-s/td-p/176430

Referenced Gerry O'Brien's work for entire working of LCD Display
- O'Brien, G. (2015, 03 26). Gerry's LCD Display related Projects. Retrieved from Digital-Circuity.com: http://www.digital-circuitry.com/Projects_LCD_DISPLAYS.htm

## Appendix
Binverter Game Instructions
  - https://github.com/upchurtd/Binverter/blob/master/BINVERTER%20instructions.docx

## Notes: 
-	If a player loses all 3 lives before completing the game, the player must reset the game and restart from level 1.
-	Levels 1-10 are decimal numbers to be converted to binary
-	Levels 11-20 are hexadecimal numbers to be converted to binary
-	Levels 21-30 are octal numbers to be converted to binary
-	If a player chooses to practice particular number system conversions, pressing key 4 on the FPGA board will jump 
        to level 11 for practice on hexadecimal conversion, and pressing key 3 will jump to level 21 for practice on octal 
        conversion.
-	If the game were to encounter a bug, the player can use switch 16 to reset the game to level 1, and use the keys to jump to a level closest to where the bug was encountered.

