# Project Overview
Musical synthesizers revolutionized music starting roughly in the late 1960s. Electronic synthesizers have continued to evolve since that time, moving from the original implementations which used discreet components and analog circuits, to sophisticated digital schemes which use samples and microprocessors to create sound. However, many audiophiles and purists consider the sound of the original analog instruments to be unrivaled by their modern digital counterparts. This is because modern, digitally generated tones are TOO perfect, too consistent, and perhaps sterile.

One of the practical reasons for the obsolescence of the original analog synth was the complexity involved in designing, producing, and maintaining this technology. The primary components such as oscillators, filters, and amplifiers are provided by discreet components and require significant, complex tuning at production and during maintenance. 

_Controlling_ the synthesizer via analog means, typically provided by an electro-mechanical piano keyboard implementing a voltage divider, is equally complicated and prone to mechanical issues.



_Note: I am familiar with these issues because I spent a number of years as musician and an electronics technician in this field._

The goal of this project is to develop a musical synthesizer which produces tones via analog means but can be _controlled_ digitally.

The digital portions of this project will be provided by a buildroot-provisioned Beagle Bone single board computer which reads inputs from a standard MIDI keyboard and outputs scaled voltages via integration with DACs. The scaled voltages will be used to drive an analog VCO (voltage controlled oscillator) and a VCA (voltage controlled amplifier), which will produce the actual waveforms via analog means. 

![diagram](https://github.com/user-attachments/assets/aa4ef00d-6f3d-4232-81a2-4eff2ed59d62)



# Target Build System
Buildroot will be used for this project, to generate a Linux kernel/filesystem which can read MIDI messages (essentially a serial protocol) sent from a Midi Keyboard. The build will also contain I2C drivers to communicate to the DACs to generate the voltages. Finally, the build will host the custom application to respond to MIDI messages, interpret them, and use them to generate appropriate scaled voltages to the analog components.

# Hardware Platform

# Open Source Projects Used

# Previously Discussed Content

# New Content

# Shared Material

# Source Code Organization

# Group Overview

# Schedule Page
# Resources
In addition to the standard packages, I plan to incorporate the I2C packages for the BeagleBone Black described [here](https://github.com/cu-ecen-aeld/buildroot-assignments-base/wiki/Beagle-Bone-Black-Devicetree-Hardware-Support)
and the USB gadget support [here.](https://github.com/Pivosgroup/buildroot-linux-kernel/blob/master/drivers/usb/gadget/Kconfig)
For the custom application I will use the queues, buffers, and asynchronous methods we covered in part 1 and part 2 of the class, referencing my work in the repository for assignments 3-and-later [here](https://github.com/cu-ecen-aeld/assignments-3-and-later-chrisr710).

