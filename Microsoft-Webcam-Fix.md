The Microsoft Lifecam supplied with the 2017 KoP has a few issues we discovered. It has a function for auto white-balance and auto exposure, and by default they are set to be on. Normally this would be great for a webcam, but for vision processing where you need consistent results its a nightmare. 

Initially, we thought the camera might save its settings if we changed them on the windows software that came with it, however this was not the case. After one power off cycle all settings where lost and we had to refresh them. With some searching, we discovered the uvcdynctrl driver for linux (which can be found [here](https://github.com/bandwidthcrunch/libwebcam-code)).

# uvcdynctrl
The uvcdynctrl driver control software has quite a few setting options for the webcam: