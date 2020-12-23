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

## Music
Best option looks like it's going to be playing through PCM. I've gotten a test working with a speaker I've cannibalized from a gimmicky push-button, which has the same two wires as the speaker on the fish. This speaker is much smaller, so I may need to amplify the signal somehow in order to make it as loud as the music on the original fish. 

I got a sample working by using [the PCM library](https://github.com/damellis/PCM/) and with a copy of EncodeAudio which I grabbed from [here](http://highlowtech.org/?p=1963).

Unfortunately it seems no matter how much I crush the audio down, there's a hard limit of four seconds on the Nano due to onboard storage space. Looking at the data from EncodeAudio, it can _definitely_ be compressed to allow more time from a file, but I don't have the time to tackle that right now. I'll have to poke at that as a side project after the holidays when I have more time. For now I've ordered a SD card breakout that will let me store more than four seconds.

Update: SD Card reader came in, and can successfully be used to play audio. There was some difficulty using `pin 6` to play audio to the tiny little speaker I have for testing. Charts list it as a `PWM` pin, but switching to `pin 9` has proven to play audio just fine. 

The small speaker I have is a little quiet, and I am relieved to see that after testing with the speaker that came with the fish that it is a suitable volume.

After welding on the SD Card reader and decluttering the rats-nest that is my two breadboards for this project, I have discovered that having the motor that lifts the fish's head on while playing audio is a no-go. It makes this weird buzzing noise if left on, and pausing it and attempting resume after the fish's head is propped up seems to indicate that it just can't do both? I'll test more tomorrow but it's starting to look like this might be falling short of the finish line. **Update:** The arduino has issues with powering the speaker, head motor, and mouth motor at the same time. Not using these three at the same time works just fine...

## Power
The Arduino Nano that I'm using to drive the fish has a 2v stepdown when being powered from `vin`. This makes safely powering the Arduino from a known good 5v power supply unfortunately impossible. For testing and debugging, power must be supplied from the 5v USB.

Because the fish expects four batteries, we can get around the 2v stepdown by using the full 6v to `vin`. Testing reveals that doing this gives the same results as if powered through USB. This hasn't been tested with the motors yet, but playing audio read from the SD Card works just fine.

It also turns out that the Nano is not a good board for battery powered projects, apparently. Power consumption can be greatly reduced by snipping off the power LED and removing a voltage regulator from the board -- I think I should probably keep the voltage regulator considering that I'm using a 6v battery power supply, a 3v SD reader, and two 2-5v motors. You can also reduce the amount of power used by using a low power library.
- [Useful forum thread detailing power usage and how to reduce it](https://forum.arduino.cc/index.php?topic=418299.0)
- [Low power library](https://github.com/rocketscream/Low-Power/)