# Welcome to the SilentG wiki!

SilentG is a Raspberry Pi program to control Silent Gliss AutoGlide 5100 curtains using 433Mhz RF Transmitter.

You will require:
    Raspberry Pi running Raspbian or similar linux distro.
    433 Mhz Receiver module to capture the codes from you curtains remote control.
    433 Mhz Transmitter to send the control codes to your curtains.

### Installing WiringPi
    sudo apt-get install git-core
    git clone git://git.drogon.net/wiringPi
    cd wiringPi
    ./build

### Installing SilentG
    cd ~
    git clone git://github.com/zincpete/SilentG
    cd SilentG
    make
