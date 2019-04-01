An Arduino microcontroller uses about 15mA to stay on without doing anything.
The TSOP38238 Receiver chip typically uses .35mA. 
The transmitter uses 100mA for forward current. For simplicity, we will say that the transmitter LED is lit up for a total of 5 minutes a day, since the battery life will depend on how often the remote is used and subsequently how often the IR LED is lit up.

A 9V battery provides 450mAh

If the LED is always on, i.e. a button is always pressed, we have:
.35mA + 15mA + 100mA = 115.35mA.
450mAh/115.35mA = 3.90 hours.

If the button is never pressed we have:
.35mA + 15mA = 15.35mA.
450mAh/15.35mA = 29.32 hours

If we go with our initial assumption that the remote is used for 5 minutes total in a day, then we have:
5 minutes/60 minutes per hour =.0833333 hours
.08333 hours *100 mA = 8.333mAh
450mAh-8.33mAh = 441.67mAh.
.35mA + 15mA = 15.35 mA
441.67mAh/15.35mAh = 28.77 hours.

So, assuming that the remote is not used in the second day, the remote will last roughly 28.77 hours before the battery needs replaced.