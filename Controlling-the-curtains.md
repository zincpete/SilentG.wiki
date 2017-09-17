### Hardware setup for controlling the curtains

![](https://github.com/zincpete/SilentG/wiki/images/433MhzTransmitter.jpg)

### Sending the captured codes open / close / stop the curtains.
Run the Curtains program specifying the code you captured earlier:

    cd ~/SilentG
    ./Curtains --send 0x1B3BFF7F3784B33A

Note, the code sent here (**0x1B3BFF7F3784B33A**) is the open code we captured before.

These codes are unique to your controller.  The above code works for my curtains, it wont work for yours.