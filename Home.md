# What is SauronPi?
SauronPi is a way to create automated cameras using a Raspberry pi and a camera module. Later on we'll work on using other models of cameras. Under this name, there are multiple sub-projects. However, for most projects, there are a common base, and each project can impact other projects developments, hence why this global project exists. As of now, the two main objectives are to develop an autonomous camera for nature photography and animal monitoring, and a network security camera.

## Nature camera
Since it has to be in nature environnement, it must resit to the weather, most noticeably the rain and water. Using concepts developed in the [3D printable waterproof boxes](https://github.com/sarinkhan/submersible-3D-printable-boxes) project, i designed an enclosure meant to contain the raspberry pi, the camera, batteries, and all the electronics. It has openings that can be closed in a waterproof way. One is for the camera , but all the others can be used for buttons, cables pass-trough, LED, etc. The box is modular, and dimensions can be set, as well as the number of openings (from none to all of them). One the finished object, there will be at least one opening for the camera hole, 3 for buttons (power on/off, time-lapse on/off and wifi on/off), and a cable pass-trough for the solar panel cables.
Ideally, the box would be able to function for any duration, as long as there is some sun every few days. (Of course after long periods, battery wear becomes a problem). 

![3D render of the box](https://cdn.hackaday.io/images/6491431459298911668.png)

## Network security camera
This one is less well defined. There will probably be an indoor and an outdoor version. Batteries are not a must as for the nature camera, perhaps an option to keep monitoring things in case of power shortage, but not with ultra long runtime in mind.  However, the nature camera could be of use here. But it will probably be simpler, to decrease costs and complexity. A motorized version is also planned, at least with pan, and perhaps tilt. Motorization can be retro-fitted on the nature camera later on.

## Events capture camera
Directly derived from the network/security camera, this one is meant for capturing event for an extended duration. It will have at least pan motorization, in order to follow an orator. I'd like to use a way to automatically follow a person, probably using openCV or simpleCV. I'll also include a way to capture sound. This one may or may not be waterproofed (first versions will probably be indoor only). A battery system may be included also.
Another feature that i want to implement is to have multiple cameras connected via wifi to synchronize, and have multiple points of view for the same event.
As for motorization, a slider may be added later on.
This project comes after the two others, because most of hardware developments will come from the two other projects (mostly from the network camera).

# Project status
As of now (April, 2016), the biggest effort is on the nature camera. The box has taken a lot of hours of design, but
it is mostly done. I expect to print the first model pretty soon, after conducting some tests. As of now, it is feature complete, but i still need to check the design sanity. There is a bug that does not impact the current development but that will have to be corrected later on ([issue 2](https://github.com/sarinkhan/SauronPi/issues/2)).
There is some work to do on software : 
* make a script to create a wifi hotspot;
* create a script to activate or de-activate the wifi;
* create a service to listen to a button and to control wifi;
* create a script for timelapse (done)
* create a service to listen to the second button and control timelapse

2016-04-04 : Case has been printed, as well as lid, gaskets and openings lids. What is missing now is the camera hole gasket and sun skirt. The electronics support has been also printed, and works well. A few modifications may be done to the camera mount to make it more solid. See : https://hackaday.io/project/4699-sauronpi-autonomous-raspi-camera/log/35212-closing-the-holes