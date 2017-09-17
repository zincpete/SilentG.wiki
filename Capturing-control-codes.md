### Hardware setup for code capturing

![](https://github.com/zincpete/SilentG/wiki/images/433MhzReceiver.jpg)

### Capture Codes
Run the Curtains program in learn mode with:

    cd ~/SilentG
    ./Curtains --learn

Now, while holding the curtain controller very close/touching the transmitted press and hold one of the buttons for a couple of seconds.
You should see the code for the button displayed.  Something like this (pressing the open button)

    pi@raspberrypi:~/SilentG $ ./Curtains --learn
    Enable Receive interrupt on pin 2
    Listening for button presses ...
    0x1B3BFF7F3784B33A
    ^C

Press Ctrl + C to exit the program.
Make a note of this code and which button you pressed.

(eg open **0x1B3BFF7F3784B33A**)

Repeat this process for the other two buttons.