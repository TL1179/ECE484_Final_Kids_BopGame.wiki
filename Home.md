Welcome to the ECE484_Final_Kids_BopGame wiki!

**Report**
--------------------------------------------
To start the game design off I made a small version with 3 buttons, 3 different LEDs, each correlating to a button, and a buzzer as can be seen in the pictures below.

The small testing board for functionality:
<kbd>
<img src="https://user-images.githubusercontent.com/95442814/235728085-a6aeebba-aa2f-433c-81ff-55aa9395d07c.png" width="250" />
<img src="https://user-images.githubusercontent.com/95442814/235728141-fa983d7a-229d-41c0-a08d-18091c162abc.png" width="250" />
</kbd>

The wiring to the Arduino Mega:
<kbd>
<img src="https://user-images.githubusercontent.com/95442814/235728202-3b5375f0-91f3-4dec-bc40-659a7e0f789b.png" width="250" />
<img src="https://user-images.githubusercontent.com/95442814/235728247-582a7abf-6503-4c61-8e45-b2cdb27b82fa.png" width="250" />
</kbd>

With this built, I tested each of the components to make sure that any problem I would run into would be code based and not due to faulty wiring or components.  Here is where I coded the initial button presses to start my code off as seen in the video at https://youtube.com/shorts/jSjRQ53slHg?feature=share.  I didn't worry about debouncing because the way I imagined the game it would just need to know when that initial press is.  This kind of gave me an issue figuring out how to make sure people wouldn't cheat later on though.  The next part of the code that was implemented was the random number generator since it is a game that randomly selects a command to have the player complete.  I accomplished this by utilizing the pseudo random number functionality that Arduino has built in.  The testing and functioning of this component of the game can be seen in the video at https://youtube.com/shorts/7ww2swm59FE?feature=share.  



**Power Improvements / Defensive Coding**
--------------------------------------------
Originally, I had just made four if statements to determine which of the four choices would be assigned for that turn of the game.  The power improvement made would be the implementation of case statements instead of the multiple if statements for the different modes that would be run depending on which pseudo random number was generated.  This would be slightly more efficient as all of the if statements wouldn't have to be read and instead only the one selected case statement would be run.  This makes it slightly faster, more efficient, and easier to read.




**Reference links:**
--------------------------------------------
LCD I2C information-
https://www.youtube.com/watch?v=9Zb9Ywj-4Xg

Reset Arduino with code-
https://arduinogetstarted.com/faq/how-to-reset-arduino-by-programming

Arduino pages for:

Case Statements-
https://reference.arduino.cc/reference/en/language/structure/control-structure/switchcase/

Tone for buzzer:
https://docs.arduino.cc/built-in-examples/digital/toneMelody

<kbd>
Button Wiring:
<img src="https://user-images.githubusercontent.com/95442814/234364837-7921bc37-367f-43ac-ac7a-7a3b5313efdb.png" width="400" />
</kbd>



<kbd>
LED Wiring:
<img src="https://user-images.githubusercontent.com/95442814/234364971-3cc362e5-d873-46de-9242-6d2011b09ce7.png" width="400" />
</kbd>

