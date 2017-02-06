#  Microsoft Webcam Fix
The Microsoft Lifecam supplied with the 2017 KoP has a few issues we discovered. It has a function for auto white-balance and auto exposure, and by default they are set to be on. Normally this would be great for a webcam, but for vision processing where you need consistent results its a nightmare. 

Initially, we thought the camera might save its settings if we changed them on the windows software that came with it, however this was not the case. After one power off cycle all settings where lost and we had to refresh them. With some searching, we discovered the `uvcdynctrl` command line utility for linux (which can be found [here](https://github.com/bandwidthcrunch/libwebcam-code)).

## uvcdynctrl
The `uvcdynctrl` command line utility has quite a few setting options for the webcam including turning off all of the Auto settings. In the main directory there is a script called `auto-off.sh`. Once you install `uvcdynctrl` on your system, running it will turn off all the auto settings of the Microsoft Lifecam and lower the camera brightness to a state usable for VR.