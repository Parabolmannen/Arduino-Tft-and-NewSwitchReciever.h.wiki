This is a Arduino project that includes showing info on a Tft display hooked up to the Arduino board.
I'm using a Arduino Uno, 2.8" Tft display, and a 433mhz reciever for the project.

The idea was to create a system for monitoring a number of sensors meassuring Temp and humidity in every room in my house. And recieve/decode rf remotes that controling some stuff. 
The tft was suposed to show a "house View" with info about temp/humidity and activated switches.

I'we got the temp/ humidity part up and running, showing info for all rooms in the house.
But when i tryed to include a library for reading rf code from the remote, i explored there was no pins left on the Arduino that was handeled by the lib. The reciever must be hooked up to ground, vcc and digital pin 2 or digital pin 3, wich are allready used by the tft.

What to do?

The temp and humidity transmitter, allso made from a Arduino, became equipped with a 433mhz reciever and some additional code to decode the signal recieved from rf remotes. Then the temp transmitter allso transmitts the remote info decoded. And now the reciever Arduino with thw tft is able towiew both info from the temptransmitters around the house and the codes transmitted by the remotes.

Next up is to write some code for showing whitch room is affekted by the code recieved from the rf remote.


