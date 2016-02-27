# Bitwig Studio | Hercules P32 DJ

THIS IS WORK IN PROGRESS AND NOT YET RELEASED...

Support script for the Hercules P32 DJ controller.

Get the latest stable release from: http://www.mossgrabers.de/Software/Bitwig/Bitwig.html

**The version in GitHub might always be in an alpha or beta state, you have been warned!**

There is also a series of in-depth tutorial videos available: *Upcoming*

## Features

The following functions are always the same in all modes.

* **Play (Right)** - Start/Stop playback. Double click to move play cursor to start of song.
* **Shift (Right)+Play (Right)** - Toggle repeat
* **Sync (Right)** - Toggle Automation Write
* **Shift (Right)+Sync (Right)** - Toggles the clip launcher automation write enabled state of the transport.
* **Cue (Right)** - Undo
* **Shift (Right)+Cue (Right)** - Redo
* **Browse** - Master Volume (fast)
* **Shift+Browse** - Master Volume (slow)
* **Loop (Left)** - Change tempo
* **Shift (Left)+Loop (Left)** - Change tempo fine
* **Loop Button (Left)** - Tap Tempo
* **Loop (Right)** - Move play cursor (fast)
* **Shift (Right)+Loop (Right)** - Move play cursor (slow)
* **Loop Button (Right)** - Toggle metronome

To change modes keep the **Right Shift* button pressed and use the lit pads on the left deck.

## Mode 1: DJ Mode

Keep the **Right Shift* button pressed and press the *first pad on the left deck* to enter that mode.

* **Crossfader** - Crossfade between A and B
* **Vol-/+** - Turn Headphone Volume Up or Down (volume of track 13)
* **Display Left** - Tempo (100 is displayed as a dot, >= 200 as two dots, e.g. 138 BPM = "3.8"; 231 BPM = "3.1.")
* **Display Right** - Displays the tempo fractions (e.g. 138.53 BPM displays "53")

### Deck Left/Right

For the *Shift* functions use the matching left or right Shift button depending if the knob/button whose function you want to trigger is on the left or right.

* **Load** - no function (should open the song browser but currently not possible)
* **3-Band EQ** - Low, Mid, High of EQ DJ (or 1st 3 parameters of any other device)
* **Record** - Turn on/off EQ of left deck
* **Slip** - Turn on/off EQ of right deck
* **Headphone** - Turn On/Off Headphone for Deck Left/Right
* **Volumefader** - Volume of track 1/8
* **Filter** - Cutoff of Filter device (device 1 of track 1/8)
* **Shift+Filter** - Resonance of Filter device (device 1 of track 1/8)
* **Filter Button** - Filter device On/Off (device 1 of track 1/8)
* **4 Knobs** - "Mix"-Parameter of device 2-4 on track 1/8
* **Shift+4 Knobs** - Volume of track 3-6/9-12 (the 4 sub-tracks)
* **4 On/Macro Btns** - Turn device 2-4 On/Off on track 1/8
* **Shift+4 On/Macro** - Mute track 3-6/9-12 (the 4 sub-tracks)
* **Pads (Sampler)** - Start clip
* **Shift (Left)+Pads (Sampler)** - Select scene range
* **Sync (Left)+Pads (Sampler)** - Stop clip playback on that track
* **Pads (Slicer)** - no function (will get functions when Bitwig API gets extensions for loop mangling)
* **Pads (Loop)** - no function (will get functions when Bitwig API gets extensions for loop mangling)
* **Pads (Hot Cue)** - no function (will get functions when Bitwig API gets extensions for loop mangling)
* **Cue (Left)** - no function
* **Play (Left)** - no function

## Mode 2: Mix Mode

Keep the **Right Shift* button pressed and press the *second pad on the left deck* to enter that mode.

