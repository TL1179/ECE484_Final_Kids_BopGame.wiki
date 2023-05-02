Welcome to the ECE484_Final_Kids_BopGame wiki!

**Report**
--------------------------------------------
To start the game design off I made a small version with 3 buttons, 3 different LEDs, each correlating to a button, and a buzzer.  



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

