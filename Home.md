Welcome to the SimonSaysCircuitGame wiki!

In class Engineering 140, students were required to create the final project of creating a Simon Says game that would take unique inputs and give users their respective outputs. Online websites to simulate the game, as well as physical lights, buttons, the Arduino board, and several wires were utilized to make building the game possible so that mistakes could be found and errors to be fixed. In an attempt to mimic the minigame of Simon Says, this project utilized components that would enable the user to successfully run the game on an Arduino Circuit Board.

To start with the project, simulating the entire game on the online website TinkerCAD was the best option. After different trials and testing, putting the apparatus together through simulation allowed me to easily put parts together and test the code for any runtime errors. In addition, TinkerCAD allowed me not only to see where I would go wrong, but it also prevented unnecessary steps; had I not used this website, I would have needed to physically put certain pieces in certain positions and run the program every single time I wanted to run the game. In the case of the code, I was able to see right then and there what errors were precluding the game from working and to look-over both the code and circuit. This lets me compare the software and the hardware with ease of access. Overall, TinkerCAD saves the time and patience that testing physically would otherwise take.
![](https://i.imgur.com/wSPvNBq.png)
This project consists of three lights, three buttons, and a Piezo Element that omits sounds to the respective inputs. The Arduino Board, the bread board, resistors, and the accompanying wires are also parts that were used to manifest the project. Each light is powered directly by the Arduino pins, which then the connects to the anode part of the LED through a 330 Ohms resistor. The pathode is in line with the respective button. This button is powered by the its own Arduino pin. The remaining corner is brought to ground, which also grounds the LED. A 10k Ohms resistor connects the button to the 5V source on the Arduino. Again, each LED has the same set-up. Lastly, the Piezo Element is connected to its own source and driven to ground itself.

Furthermore, the coding aspect is what gives the schematic its purpose. Despite the three lights maintaining the same structure, they are each given unique characteristics; the colors and the sounds. The code can also be described as following a repeated direction, but only to differentiate the three buttons and LED's. The game indicates if the user is correct or incorrect in the sequence. In addition, the code allows the game to indicate if the user finishes the number of levels initially set. Each of these scenarios have their own functions in the code with their unique sounds and light patterns.

Overall, recreating the Simon Says game turned out to be successful with only one flaw: the game was not able to keep the same pattern it would have in the previous sequence. Despite actually incrementing the number of lights to be displayed, every level showed a different pattern the user was to input. The coding process was a bit challenging as I was required to code in a different language than I am used to, C. In the end, the project was enjoyable and my experience with wiring, coding, and combining hardware with software has increased, a quality I wish to continue improving.

Fritzing:![](https://i.imgur.com/qV2Vdht.png)
Schematic:

![](https://i.imgur.com/BW7321u.png)

Parts List:
![](https://i.imgur.com/vm55DRo.png)


![](https://i.imgur.com/qsnud8Y.png)
