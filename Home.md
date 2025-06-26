# Project Overview
Musical synthesizers revolutionized music starting roughly in the late 1960s. Electronic synthesizers have continued to evolve since that time, moving from the original implementations which used discreet components and analog circuits, to sophisticated digital schemes which use samples and microprocessors to create sound. However, many audiophiles and purists consider the sound of the original analog instruments to be unrivaled by their modern digital counterparts. This is because modern, digitally generated tones are TOO perfect, too consistent, and perhaps sterile.

One of the practical reasons for the obsolescence of the original analog synth was the complexity involved in designing, producing, and maintaining this technology. The primary components such as oscillators, filters, and amplifiers are provided by discreet components and require significant, complex tuning at production and during maintenance. 

_Controlling_ the synthesizer via analog means, typically provided by an electro-mechanical piano keyboard implementing a voltage divider, is equally complicated and prone to mechanical issues.



_Note: I am familiar with these issues because I spent a number of years as musician and an electronics technician in this field._

The goal of this project is to develop a musical synthesizer which produces tones via analog means but can be _controlled_ digitally.

The digital portions of this project will be provided by a buildroot-provisioned Beagle Bone single board computer which reads inputs from a standard MIDI keyboard and outputs control voltages via the use of DACs (Digital to analog converters). The control voltages will be used to drive an analog VCO (voltage controlled oscillator) and a VCA (voltage controlled amplifier), which will produce and shape the actual waveforms via analog means. 

![diagram](https://github.com/user-attachments/assets/aa4ef00d-6f3d-4232-81a2-4eff2ed59d62)



# Target Build System
Buildroot will be used for this project, to generate a Linux kernel/filesystem with the appropriate capabilities to run the synthesizer. Capabilities include reading MIDI messages (essentially a serial protocol) sent from a Midi Keyboard over USB. The build will also contain I2C drivers to communicate to the DACs to generate the voltages. Finally, the build will host the custom application to respond to MIDI messages, interpret them, and use them to generate appropriate scaled voltages to the analog components.

# Hardware Platform
BeagleBone Black (already acquired and in the supported hardware).

# Open Source Projects Used
I plan to incorporate the I2C packages for the BeagleBone Black described [here](https://github.com/cu-ecen-aeld/buildroot-assignments-base/wiki/Beagle-Bone-Black-Devicetree-Hardware-Support) and the USB gadget support [here.](https://github.com/Pivosgroup/buildroot-linux-kernel/blob/master/drivers/usb/gadget/Kconfig)


# Previously Discussed Content
For the custom application I will use the queues, buffers, and asynchronous methods we covered in part 1 and part 2 of the class, referencing my work in the repository for assignments 3-and-later [here](https://github.com/cu-ecen-aeld/assignments-3-and-later-chrisr710).


# New Content
New content will include the defconfig and creation of packages required for the build. This will include a custom application to interpret the Midi messages and translate them to appropriate control voltages via the DACs. 

# Shared Material
I will be working on this project alone.

# Source Code Organization
Source code will be in this repository, dedicated to the project. https://github.com/chrisr710/final-project-assignment-CRowland

# Group Overview
I will not be doing this project as part of a group. The demands of my schedule outside of the coursework make it difficult to collaborate.

# Schedule Page
Linked [here.](https://github.com/users/chrisr710/projects/1)

# Video Page
Linked [here.](https://github.com/chrisr710/final-project-assignment-CRowland/wiki/Chris's-Final-Project-Video)

# Build Notes
If you want to repeat this and build your own version of this, awesome! (and a bit surprising). The Buildroot version used to build this is 2024.02.8-30-g4088777f7b. First clone this repository, then clone buildroot as a submodule in the same directory as the midi-reader directory and the base_external directory. Use the provided build script to build, give it an hour or 2, then you can download the sd card image and burn it to an sd card (with dd, or balena etcher, etc.). 
I have attached the schematic for the VCO. The VCA was a custom ad-hoc design using a BJT and an LM358 op amp. This was not an electronics project, per se, and did not want to spend too much time perfecting the analog circuitry. 

