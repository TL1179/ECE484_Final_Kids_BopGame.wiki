Welcome to the ECE484_Final_Kids_BopGame wiki!

# **Report**
### Testing Design
To start the game off I made a smaller version than I was planning to have with 3 buttons, 3 different LEDs, each correlating to a button, and a buzzer as can be seen in the pictures below.

The small testing board for functionality:
<p align="center">
<kbd>
<img src="https://user-images.githubusercontent.com/95442814/235728085-a6aeebba-aa2f-433c-81ff-55aa9395d07c.png" width="250" />
<img src="https://user-images.githubusercontent.com/95442814/235728141-fa983d7a-229d-41c0-a08d-18091c162abc.png" width="250" />
</kbd>
</p>

The wiring to the Arduino Mega:
<p align="center">
<kbd>
<img src="https://user-images.githubusercontent.com/95442814/235728202-3b5375f0-91f3-4dec-bc40-659a7e0f789b.png" width="250" />
<img src="https://user-images.githubusercontent.com/95442814/235728247-582a7abf-6503-4c61-8e45-b2cdb27b82fa.png" width="250" />
</kbd>
</p>

With this built, I tested each of the components to make sure that any problem I would run into would be code based and not due to faulty wiring or components.  Here is where I coded the initial button presses to start my code off as seen in the video at https://youtube.com/shorts/jSjRQ53slHg?feature=share.  I didn't worry about debouncing because the way I imagined the game it would just need to know when that initial press is and if it was the correct button.  This kind of gave me an issue figuring out how to make sure people wouldn't cheat later on though.  

### Pseudo Random Numbers
The next part of the code that was implemented was the random number generator since it is a game that randomly selects a command to have the player complete.  I accomplished this by utilizing the pseudo random number functionality that Arduino has built in to create a random number from a large span and then take the modulus of 3 from that number since there are 3 options to choose from being the case statements of 0 to 2.  The testing and functioning of this component of the game can be seen in the video at https://youtube.com/shorts/7ww2swm59FE?feature=share.  

Seed code for initializing the random numbers
<p align="center">
<kbd>
<img src="https://user-images.githubusercontent.com/95442814/235737215-7d710cdf-83ac-47c2-b341-09685f135cba.png" width="400" />
</kbd>
</p>

Random number generator to get 0 through 3
<p align="center">
<kbd>
<img src="https://user-images.githubusercontent.com/95442814/235737160-35948089-7999-433e-bcd0-c67d270a7892.png" width="400" />
</kbd>
</p>

### Initial Game Testing
After getting the randomness of the game figured out and having the buttons, LEDs, and buzzer working as hoped, the next step was starting to test out the game code with all of these elements combined.  Here is where I ran into some issues with the timing of the game.  I needed to continue the game without always stopping the code.  After some researching I started to utilize **"millis()"** in place of the **"delay()"**.  This allows the program to continue to run, but you can keep track of how long something has gone on for.  This allowed me to stop the game if the player hadn't pressed the button fast enough and also easily decrease the amount of time that the player has to hit the buttons each round they play.  This stage can be seen at the video https://youtube.com/shorts/HIULmS31DdA?feature=share.

### Added LCD
The next addition of the game was an LCD to display the players score and what they messed up on to show them whether they were too slow or pressed the wrong button.  I used the I2C module so I could use less pins and simplify the design with the LCD and all of the other wiring.  I got most of the information on how to implement this from the video at https://www.youtube.com/watch?v=9Zb9Ywj-4Xg.  I also went ahead and added on another button and LED to the game which necessitated a larger breadboard to hold it all on along with adding in the needed code for another case, bringing it to 4 total, and altering the pseudo random number generation to be from 0 to 3.  Here is the video of these additions to the game https://youtu.be/8rEg1Guq_n4.  I believe this is also the step where I changed the difficulty of the game from being 4 hard coded steps of -0.2 seconds after every 3 rounds to be based on the count and how far the player had progressed.  This code is seen below in the "Increasing difficulty" code where I would take off 0.1 seconds every round the player progressed.

Implementation of needed library
<p align="center">
<kbd>
<img src="https://user-images.githubusercontent.com/95442814/235746804-a8515a44-3ce3-4ec0-ae4e-076560c7deee.png" width="400" />
</kbd>
</p>

Use of lcd at start of code
<p align="center">
<kbd>
<img src="https://user-images.githubusercontent.com/95442814/235746870-0d47a113-4e6a-41a1-ad9a-e349c5e6b3e5.png" width="400" />
</kbd>
</p>

Increasing difficulty
<p align="center">
<kbd>
<img src="https://user-images.githubusercontent.com/95442814/235763795-d85ce136-0fca-4c9d-9a7c-ff155b750b0e.png" width="400" />
</kbd>
</p>

New wiring for larger breadboard
<p align="center">
<kbd>
<img src="https://user-images.githubusercontent.com/95442814/236337764-d96e50b2-23a6-4239-b4ac-87cd1077691d.png" width="250" />
<img src="https://user-images.githubusercontent.com/95442814/236337719-b9ec56b0-8715-4de1-a4ff-83a1cf7d1346.png" width="250" />
</kbd>
</p>

I2C module for LCD
<p align="center">
<kbd>
<img src="https://user-images.githubusercontent.com/95442814/236337343-47dedd95-ee93-4252-8ad6-a7661fc36a1d.png" width="250" />
<img src="https://user-images.githubusercontent.com/95442814/236337550-7aa7a1cd-c059-4690-857d-a29fc0fea4a0.png" width="250" />
</kbd>
</p>




### Testing Extra Cases
Since the game was pretty much working at this point I started to polish it up.  This is the step where I flushed out all of the button options that could happen such as two or more buttons at once or a wrong button pressed after the right button had been pressed.  The "Final implementation for wrong button pressed" code below covers the case where the incorrect button is pressed or any of the incorrect buttons are pressed along with the correct one.  Since it just ends the game, there is no need to take into account if  multiple wrong ones were also pressed in the case of the correct button not being pressed at all.  This leaves a little gap where the correct button can be pressed and then another incorrect button can then be pressed as previously mentioned.  I ultimately used the "Implementation for case of multiple buttons being pressed" code below as my fix to this.  It consists of a wait command of sorts where the rest of the time that the player has for the button the program is waiting for one of the wrong buttons to be pressed.  This stage can be seen from this video at https://youtube.com/shorts/2orHrKX2Fn4?feature=share.

Implementation for case of multiple buttons being pressed
<p align="center">
<kbd>
<img src="https://user-images.githubusercontent.com/95442814/235754606-581f81ef-3484-4ce1-afc0-77444d2cd811.png" width="400" />
</kbd>
</p>

Final implementation for wrong button pressed
<p align="center">
<kbd>
<img src="https://user-images.githubusercontent.com/95442814/235755688-84065c6c-9971-4417-ba9d-d8dfbd33e924.png" width="400" />
</kbd>
</p>



### Final Test of Game
After all of the work getting the bugs out from timing issues, trying possible power improvements, and adding on a 4th option and LCD I found an issue that I'm still not completely sure what was causing it.  After around 35 seconds of running without starting the game, so just on the "Press button to start" screen, I would go to start it and then it would immediately say that I had the 2 seconds to press the right button even though I never got time to do it.  I solved this issue by adding in the "Reset every 30 seconds" code below that would refresh the board, and so the **"millis()"** timer, since there was not way to reset it with a line of code because it just kept track of how long the program had been running.  I think if I could improve anything it would be finding a better way to fix this issue that I had with the timing being thrown off after setting idle for more than 35 seconds.  Here is where you can see the final test of the game in the video at https://youtu.be/M6S1dbZLbiQ.

Reset every 30 seconds
<p align="center">
<kbd>
<img src="https://user-images.githubusercontent.com/95442814/235762220-0c252cb8-8258-4ceb-9ee9-1f13fa9e65f4.png" width="400" />
</kbd>
</p>



# **Final Demo**
https://youtu.be/5QrQaB3HNaU



# **Power Improvements / Defensive Coding**
Originally, I had just made four if statements to determine which of the four choices would be assigned for that turn of the game.  The power improvement made would be the implementation of case statements instead of the multiple if statements for the different modes that would be run depending on which pseudo random number was generated.  This would be slightly more efficient as all of the if statements wouldn't have to be read and instead only the one selected case statement would be run.  This makes it slightly faster, more efficient, and easier to read.




# **Reference links**
LCD I2C information-
https://www.youtube.com/watch?v=9Zb9Ywj-4Xg

Reset Arduino with code-
https://arduinogetstarted.com/faq/how-to-reset-arduino-by-programming

Arduino pages for:

Case Statements-
https://reference.arduino.cc/reference/en/language/structure/control-structure/switchcase/

Tone for buzzer:
https://docs.arduino.cc/built-in-examples/digital/toneMelody

<p align="center">
<kbd>
Button Wiring:
<img src="https://user-images.githubusercontent.com/95442814/234364837-7921bc37-367f-43ac-ac7a-7a3b5313efdb.png" width="400" />
</kbd>
</p>

<p align="center">
<kbd>
LED Wiring:
<img src="https://user-images.githubusercontent.com/95442814/234364971-3cc362e5-d873-46de-9242-6d2011b09ce7.png" width="400" />
</kbd>
</p>

