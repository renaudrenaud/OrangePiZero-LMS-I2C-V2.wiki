Welcome to the OrangePiZero-LMS-I2C-V2 wiki!

# Introduction

Since many years I was dreaming about Logitech Media Server and Players. I am an owner of many Logitech Duet, two Logitech Touch and I have plenty of Raspberry Pi at home, using Squeezelite or [PicorePlayer](https://sites.google.com/site/picoreplayer/home).

Then I wanted to do something more exciting: I wrote some python code to manage an LCD (16x2 or 20x4) with a Single Board Computer for showing the Artist Name, Album Name etc...

I discovered [PyLMS](https://github.com/jinglemansweep/PyLMS) and it allows me to write the first version, but this library is a bit bugged and one point is not working at all: it is imposible to get the bitrate.

Anyway I was happy with my code... Until I discovered [LMSTools](https://github.com/elParaguayo/LMSTools). LMSTools is better than PyLMS and allows to get the bitrate. LMSTools is not bugged (as far as I know) and installation process is simpler.

This is why I wrote an new version of the code.

