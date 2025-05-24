# Project Overview
Analog musical synthesizers revolutionized music in the 1970s through the 1980's. Electronic synthesizers have continued to evolve since that time, but many audiophiles and purists consider the sound of the original analog instruments to be unrivaled by their modern digital counterparts. This is because modern, digitally generated tones are TOO perfect, too consistent, and perhaps sterile.

One of the practical reasons for the obsolescence of the original analog synth was the complexity involved in designing, producing, and maintaining this technology. The primary components such as oscillators, filters, and amplifiers are provided by discreet components and require significant, complex tuning at production and during maintenance. 

Controlling the synthesizer via analog means, typically provided by an electro-mechanical piano keyboard arranged as a voltage divider, is equally complicated and prone to mechanical issues.

_I am aware of most of these issues because I spent a number of years as a repairman in this field_

The goal of this project then would be to develop a digitally CONTROLLED analog synthesizer which can produce tones that are _generated _via analog means but _controlled_ digitally.

The digital portions of this project will be provided by a buildroot-provisioned BeagleBone SBC which reads inputs from a standard MIDI keyboard and outputs scaled voltages via integration with DACs. The scaled voltages will be used to drive a VCO (voltage controlled oscillator) and a VCA (voltage controlled amplifier), which will produce the actual waveforms via analog means. 

This configuration maintains 

# Target Build System
Buildroot will be used for this project.
