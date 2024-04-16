**Menu – Sections** 

Enter the number of sections of the implement. Each section has a width and a switch number that controls it. There can be up to 128 sections. Sections can also be entered as zones as in AOG. When the section count is changed in AOG it also changed in RC.

**Menu – Relays**

There can be up to 16 relays per module and 8 modules for a total of 128 relays. Each relay is assigned a section number. Each relay can be do different tasks:
1.	Section
	* relay is controlled by section switch
2.	Slave
	* relay is on when any section relay is on and off when all section relays are off
3.	Master
	* relay is on when any section relay is on and turns off before section relays turn off
4.	Power
	* on all the time
5.	Invert Section
	* relay is on when section is off
6.	Hydraulic Up
7.	Hydraulic Down
8.	Tram Right
9.	Tram Left
10.	Geo Stop

**Menu – Comm**

The rate modules can be connected to RC through a serial/usb connection. A switch box can also be connected by serial/usb. These will auto reconnect at startup.
