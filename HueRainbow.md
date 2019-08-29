Initializer

`HueRainbow(int speed)`
Initialize a HueRainbow that will shift at set rate, realistically this should be between -20 and 20

Functions

`setHue(int hue)`
Sets the starting hue, probably not needed since the hue shifts constantly

`setSaturation(int sat)`
Sets the saturation, 0=white 255=full color

`setBrightness(int bright)`
Sets the Brightness, 0=off 255=max

`setSpeed(int speed)`
Sets the rainbow shift rate, realistically this should be between -20 and 20
A negative number will make the rainbow flow up the strip a positive number will make the number flow down the strip

`setWaveShift(bool wave)`
Enables variable shift rates based on a sin function

`setWaveStats(int beats, int min, int max)`
Customizes the sin function, Beats is how many waves per second, min is the min shift speed, max is the max shift speed

`draw(Display* display)`
Draws the rainbow