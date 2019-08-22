***
# Productions

This page contains documentation of how productions are to be created and used by the cognitive modeler, how they are implemented and executed in the Python ACT-R system.

###### Page Sections
* [Use of Productions](#use-of-productions)
  * [Adding productions to a model](#)
  * Capabilities of productions (what can a production do in a model?)

* [Programming of Productions](#)
  * Functions to productions
  * Scheduling of productions
  * Firing of productions

#### Use of Productions
###### Adding Productions to a model
Adding productions to a model requires
```python
class agent(ProductionSystem):
  # Create a buffer

  def example_production(buffer="string"):
    # body of the productions
    # no access to self
    # can access buffer and contents
    # can access and use modules
```

- must inherit from ProductionSystem or inherit from class which inherits from ProductionSystem, such as the [ACTR class](#).
#### Programming of Productions
In the Python ACT-R system productions are represented by the Production class and are constructed from an agents functions. Productions are originally written as functions before they are turned into productions by the a [ProductionSystem](#).
###### Functions to Productions
Functions of an agent are disassembled and turned into productions.

Steps to a production:
function > method / method generator wrapper > production

Before an agent can be run in a simulation it's class instance must be converted. This happens when... When an agent is converted (see [here](#) for more info on the convert function), among other things, the agent's functions are turned wrapped into methods. This occurs for the base Model class and is the first step to getting productions.

Second, method wrapped functions are converted into productions by a ProductionSystem.
