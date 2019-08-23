***
# Python ACT-R

Welcome to the Python_ACT-R_Documentation wiki!

This page acts as the main page to the Python ACT-R documentation wiki. Here is a brief overview of the Python ACT-R system and components. Included in this page is also a general overview and examples of how models are programmed.

###### Page Sections
* [Python ACT-R System](#python-aCT-R-system)
  * [Everything is an Agent](#Everything-is-an-Agent)
  * [The Environment](#The-Environment)
  * [Running the Environment](#Running-the-Environment)
  * [Model Hierarchy](#Model-Hierarchy)
  * [Model Inheritance](#Model-Inheritance)
  * [Modules, Buffers, and Productions](#Modules-Buffers-and-Productions)
* [Using Python ACT-R](#Using-Python-ACT-R)
  * [It's not really Python but it is](#It's-not-really-Python-but-it-is)
  * [The Basics](#The-Basics)
  * [Using Modules and Buffers](#Using-Modules-and-Buffers)
  * [Tutorials and Resources](#Tutorials-and-Resources)

### Python ACT-R System
Python ACT-R is an implementation of the cognitive architecture ACT-R written in Python by Terrence C. Stewart and Robert L. West at Carleton University, Canada. It is an agent based system used to run simulations with one or more agents in a virtual environment.

A simulation is written in python using the ccm library and then is run as a python program. A simulation consists of one or more agents with a series of events and productions being executed. A scheduler keeps track of running events while models add events to the scheduler. New events being added to the scheduler and then being executed by agents keep the system running.

ACT-R is implemented through one of the available models in the ccm library.

##### Everything is an Agent
Agents in Python ACT-R are represented by the [Model class](#), the base class of all other models in the system, and contains an instance of the scheduler and necessary functions.

A simulation using Python ACT-R runs by calling the run command of an agent. The agent being run acts as the environment which all other agents run within and can interact in.

Representations of a real life object, such as a tree can be represented as an agent within the environment. It is possible to also represent a tree as a piece of information stored within an already existing agent as a [buffer](#). The main difference is a tree represented as an individual agent is more realistic and can interact with other agents in the system, while the later can not directly do so and only really exists as a piece of information in an agent.

As an agent or as information within an agent, everything in a Python ACT-R simulation is represented through agents. Even the environment is an agent as it is a Model class instance.

##### The Environment
The environment is a class which the user writes. It inherits from the Model class and is used to run a simulation. The environment class is where you can add all of the objects needed in a simulation as class attributes in either the class declaration or using the "." operator with an environment instance. The attributes added must be a Model class or one of the other Model classes in the ccm library.

ex:
  ```python
  import ccm

  class Environment(ccm.Model):
    # Adding objects in environment class as class attributes
    bread  = ccm.Model(isa='bread',location='on_counter')
    cheese = ccm.Model(isa='cheese',location='on_counter')

  # Make an instance of the environment
  env = Environment()
  # Use the "." operator to add an object to the environment
  env.ham = ccm.Model(isa='ham',location='on_counter')
  ```

An empty environment can also be created using *pass* to be populated with agents later:
  ```python
  class Environment(Model):
    pass

  env = Environment()
  ```
Note that the class name for the environment does not need to be a specific name. You may name your environment 'Park' if your simulation is simulating an agent in a park, allowing for good program readability.

##### Running the Environment
An environment with agents is needed to run a simulation. A simulation starts when the environment is run using its run() command. When the environment is run events can occur and productions can fire.

When a model is run, this includes the environment, the agent checks if it is converted and if it isn't it calls its convert function. So, upon running the environment there is some initial setup that occurs before the simulation really starts. A copy of the environment's scheduler is given to each agent in it and a

##### Model Hierarchy
The structure of agents are organized in a tree-like hierarchy, where the “root”, the top of the hierarchy, is the environment. Any model object within a class (is an instance to that class) is a child of that class. For example, any modules of an agent are children of that agent, and modules can access or alter parameters of the agent by accessing their parents.

An agent can alter its environment or check specific values of its contents by looking through its parent hierarchy.

The scheduler of a model is also copied from the parents scheduler (singleton design) and so all agents have access to the same scheduler instance.

##### Model Inheritance
As stated earlier, the Model class is the base class of agents in Python ACT-R. All types of agents must inherit from the Model class as it's bas class.

There are main 3 types of agents:
  1. Model (Base model)
  2. Production System
  3. ACTR

###### Model:
Is the base agent class for everything running in the system. The environment is a Model instance

###### ProductionSystem:
A Model with productions
- Handles the firing of it’s own productions
- Takes care of converting functions into productions

###### ACTR:
Is the
- Has a production system
- Contains cognitive features of ACTR resulting in an agent under the ACT-R cognitive theory

##### Modules, Buffers, and Productions
