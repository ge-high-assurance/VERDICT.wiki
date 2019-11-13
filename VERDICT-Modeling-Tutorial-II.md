# VERDICT Modeling Tutorial II

## Introduction

This tutorial allows the reader to consolidate the concepts introduced in the [first tutorial](VERDICT-Modeling-Tutorial), and learn new modelling aspects through a new example. This time we will design a simplified version of a cruise control system. We will present a high-level specification of the system, then we will decompose the top-level component into subcomponents, and finally we will annotate each component with an assume-guarantee contract describing its expected behavior.

## High-level specification

The main function of a cruise control system is to automatically control the throttle of a motor vehicle to keep the velocity constant. We will assume the driver can interact with the cruise controller with six buttons: on/off, set, inc, dec, resume, and cancel. The on/off button moves the controller to a _ready_ state when the system is _off_, and turns the controller _off_ in any other case. From the _ready_ state the controller moves to the _on_ state if the user presses the set button, provided that the current speed is within a minimum and maximum value. When the controller is turned _on_, the desired speed is set as the current speed of the vehicle. In the _on_ state the driver can increase and decrease the desired speed by pressing the inc and the dec buttons, respectively. If the driver accelerates by pushing the gas pedal the speed increases, but it will go back to the desired speed when the gas pedal is released. If the driver brakes or press the cancel button, the controller goes into a _paused_ state but the desired speed is remembered. The controller can be brought to the _on_ state by pressing the resume button. The following figure shows the inputs and outputs of the cruise control system:

## System Decomposition

Conceptually, the cruise controller can be decomposed in two subcomponents: component `SetSpeed` which , and component `ControlSpeed` which.

# AADL Model

## Full AADL Model

The final AADL model for the Cruise Controller is available [here](https://github.com/ge-high-assurance/VERDICT/blob/master/models/CruiseController/CruiseController.aadl).