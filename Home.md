***
# Python ACT-R

Welcome to the Python_ACT-R_Documentation wiki!

This page acts as the main page to the Python ACT-R documentation wiki. Here is a brief overview of the Python ACT-R system and components. Included in this page is also a general overview of how models are programmed.

###### Page Sections
* [Python ACT-R System](#python-aCT-R-system)
  * [Everything is an Agent](#Everything-is-an-Agent)
  * [The Environment](#The-Environment)
  * [Running the Environment](#Running-the-Environment)
  * [Model Hierarchy](#Model-Hierarchy)
  * [Modules, Buffers, and Productions](#Modules-Buffers-and-Productions)
* [Using Python ACT-R](#Using-Python-ACT-R)
  * [It's not really Python but it is](#It's-not-really-Python-but-it-is)
  * [The Basics](#The-Basics)
  * [Using Modules and Buffers](#Using-Modules-and-Buffers)
  * [Tutorials and Resources](#Tutorials-and-Resources)

#### Python ACT-R System
Python ACT-R is an implementation of the cognitive architecture ACT-R written in Python by Terrence C. Stewart and Robert L. West at Carleton University, Canada. It is an agent based system used to run simulations with one or more agents in a virtual environment.

A simulation is written in python using the ccm library and then is run as a python program. A simulation consists of one or more agents with a series of events and productions being executed. A scheduler keeps track of running events while models add events to the scheduler. New events being added to the scheduler and then being executed keep the system running.

ACT-R is implemented through one of the available models in the ccm library.

##### Everything is an Agent
A simulation using Python ACT-R runs by calling the run command of an agent. This agent act as the environment which all other agents interact in.



##### The Environment
##### Running the Environment
##### Model Hierarchy
##### Modules, Buffers, and Productions
