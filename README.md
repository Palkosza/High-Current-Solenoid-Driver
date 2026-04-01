# High-Current-Solenoid-Driver

## Overview

This project is a custom-designed high-current driver circuit for controlling solenoids and electromagnetic actuators using PWM.

The system is designed to handle fast current pulses while maintaining stability and efficiency.

## Features

* High-current MOSFET switching stage
* PWM-based current control
* Designed for inductive loads (solenoids/coils)
* Flyback protection and transient suppression
* Compact PCB design (KiCad)

## Hardware Design

The circuit includes:

* N-channel MOSFET
* Gate driver
* Flyback diode for inductive load protection
* Power supply filtering


## PCB

Designed in KiCad with attention to:

* high-current trace routing
* thermal considerations
* minimal parasitic inductance

## Firmware

The firmware uses PWM to control the energy delivered to the coil.

Key aspects:

* adjustable duty cycle
* timing control for pulse shaping
* simple interface for testing
