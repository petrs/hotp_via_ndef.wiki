## Build

Clone repo

    git clone git@github.com:petrs/hotp_via_ndef.git

Build with ant (target is applet)

    ant applet

Done :) Your cap file is ready to be deployed on card.

## Install

You can use [GlobalPlatformPro](https://github.com/martinpaljak/GlobalPlatformPro) opensource tool to install applet on java card

    gp -install NDEFotpGenerator.cap -default

