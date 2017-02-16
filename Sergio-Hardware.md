#Sergio Hardware#
Low level control software. 

Before the Sergio hardware can be controlled, the software must be aware of it. This is realized by means of a number of .launch files. These files, in the launch directory, establish a connection between the Beckhoff/EtherCAT I/O system and the Orocos control layer for the respective piece of hardware. Basically, these are configuration files for SERGIO's controllers.

The launchfiles relate to the SOEM EtherCAT master, the base, dynamixel motors (head, torso LRF), and the torso. Orocos .ops files are located in the ops directory.

