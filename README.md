Simon Says – Arduino Memory Game
COMP 120 – Project 2

Group members: Attila, Saular, Tyler

Project Overview
Simon Says is a memory game built with an Arduino Uno. The game flashes a random pattern on two LEDs, and the player repeats it with two buttons. Each correct round makes the pattern one step longer. A piezo buzzer plays sounds for the start of the game, correct rounds, mistakes and game over.

How to Play
The buzzer plays an intro tune to start the game.
Watch the LEDs. Each light stays on for 250 ms.
Repeat the pattern with the buttons: left button for the left LED, right button for the right LED.
Get it right and you hear a success sound and move to the next level.
The game ends if you press the wrong button or take more than 3 seconds.
Press either button to play again.

Example: If the pattern is LLRLR, press Left, Left, Right, Left, Right.

Component
2 LEDs with 220 Ω resistors
2 push buttons with 1 kΩ pull-up resistors
1 piezo buzzer
Jumper wires

Circuit
| Part | Arduino Pin |
|---|---|
| Left LED | 11 |
| Right LED | 12 |
| Left button | 7 |
| Right button | 6 |
| Piezo buzzer | 10 |

The buttons use pull-up resistors, so they read LOW when pressed.

Tinkercad Simulation
<img width="1295" height="702" alt="arduino" src="https://github.com/user-attachments/assets/2dc4593f-ed46-41b0-a374-b1341ea43774" />

Hardware Circuit
<img width="2880" height="2160" alt="IMG_1830" src="https://github.com/user-attachments/assets/218ae537-c776-4a4e-a0b4-7fd693920d8c" />


How to Run
Build the circuit using the pin table above.
Open comp120_project2.ino in the Arduino IDE and upload it to the Arduino Uno.
Open the Serial Monitor at 9600 baud to see the game output.

In Tinkercad, paste the code into the Text code editor and click Start Simulation.

Sample Serial Monitor Output

Level 2:        
LED sequence: LR   
You pressed: LR    
Correct! Move to Level 3!   
   
Level 3:   
LED sequence:LRR   
You pressed: LRL   
Wrong! Game Over!   



Code Design
Functions: The code is split into small functions that each do one job, such as showSequence(), checkPlayer(), waitForPress() and a separate function for each sound.
Array: The pattern is stored in the sequence array (1 = left, 0 = right). Each level adds one random step to the end.
Constants: Pins and timings are named constants, like LIGHT_ON_TIME and RESPONSE_TIME_LIMIT.
No global variables: The only globals are constants. Functions share data through parameters and return values.
static: sequence and level are static inside loop(), so they keep their values between levels.
some small things might need a bit of changing
