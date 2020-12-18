## Fish

- It looks like the board they use has no removable memory (as to be expected), and part of the PCB is blacked out. Maybe that's the area that's determining whether or not to sing song #1 or song #2?
- 4 batteries at 1.5v each means 6v available power
- The fish's body and mouth look to be controlled by two motors. The orange and black wire control the body while the grey and red control the mouth. Playing around with voltage shows that the orange/black wires control the head -- I thought the tail moved on these things, too?
  - Tail moves if you reverse polarity

|State|Cable|Voltage|
|-----|-----|-------|
|Head Up|Orange|+3v|
||Black|GND|
|Tail Up|Orange|GND|
||Black|+3v|
|Mouth Open|Red|+3v|
||Grey|GND|

- Motors seem to reset when no power supplied
- Regular operating voltage supplied seems to be anywhere from 2-4.5v according to voltmeter
- 