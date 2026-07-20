# Possible Improvements for FS27 and Beyond

If you're here, it's because you've been pointed this way looking for how to improve upon my near perfection. Well, you're in luck because I've already thought of a few things to keep you busy for at least a few months. My Five LGR2027 Commandments (pending approval) are as follows:

## Design PCB and Housing for RCV Pico+Radio

I never got around to designing and soldering a PCB together that mounts the receiver Pico to a Core1121-HF module permanently. Currently this is a breadboard-housed hodgepodge. My goal for this would be to design a PCB that houses them, as well as 3D print a watertight case that has two ports into it; micro-usb for Pico connection, and an aerial port so that the aerial/aerial cable can be screwed into it. You could also mount the receiver aerial to this box and have it all as one unit but that's up to you.

## Improved Housing for DAQ On-Vehicle

I'm awful at CAD, so the DAQ box is a bit shoddy. I'd want an improved one that also features more simplified connectivity whilst also slimming the profile down. You could also amend the PCB to remove the now-redundant parts (the 40-pin connector, namely). This would ideally also just have ports for screwing in the GPS and 2.4GHz antennae so as to minimize the number of tiny cables hanging out of the damn thing. The screw terminals were also a bit of a pain this year so any solution to that would be welcome. Oh and finally, I'd re-make the 12-24V to 5V buck converter board since the existing one experienced a catastrophic failure and had to be amended, as well as figuring out a better way to mount it than double-sided tape.

## Over-The-Air Updates for On-Vehicle Pico

Replacing the Pico 2 with a Pico 2W would let us do OTA firmware updates and reduce the amount of plugging-in to the DAQ in the car. This would be dead useful unless you really want to get very familiar with the legs of whoever is currently sitting in it. You can do this by hosting a web server on it and allow client connections to upload new binaries then forcing a re-flash. I think. More research needed (that's your job). This overall means that when the DAQ is built (ideally more robustly than FS26), it can be simply installed in the car and left UNTOUCHED because everything else can be done remotely save for serial monitoring over USB for debugging.

## Re-Integrate FT550 and More Sensors

Self-explanatory. The code is still in there for pity's sake. Have a go, if you get lost, get in touch with me and I will attempt to find time in my deeply busy and important schedule of work and video games to help you. Once you've managed to re-integrate the FT550, bug whoever is in charge to let you install that rotary encoder we've been hoarding for ages onto the wheel to get a steering angle measurement, as well as WHEEL SPEED SENSORS. Finally.

## Improve Range

This one's a bit of a tricky one. I found during FS26 that when sitting in the grandstands or on the grassy knoll, I only got signal for the closest half of the Sprint/Endurance course to myself. Occasional packets found their way to me from the other end but this was rare. I obviously didn't have the time or ability to improve this at Competition so the task falls to you! Change the aerials, move them or whatever you want to try, just see if you can improve the range. Typical motorsport telemetry has multiple receivers positioned around the track to solve this problem but I believe with such a small course (relative to Silverstone in its entirety) I believe we should be able to get full coverage with just one.

---

That's all, folks! Best of luck!