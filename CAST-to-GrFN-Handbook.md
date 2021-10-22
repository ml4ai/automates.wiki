# CAST to GrFN Code

## File Locations

### CAST to GrFN Pipeline Files

* `automates/program_analysis/CAST2GrFN/cast.py` - Contains the main CAST class that holds the cast node structure and helper methods.
* `automates/program_analysis/CAST2GrFN/model/cast/*.py` - CAST node data model. Outlined [here](https://ml4ai.github.io/automates-v2/cast_v1.0.0.html).
* `automates/program_analysis/CAST2GrFN/visitors/cast_to_air_visitor.py` - This file implements a CAST node visitor. This is the code that turns CAST into AIR and is called from the CAST object in `cast.py`. 
* `automates/program_analysis/CAST2GrFN/model/cast_to_air_model.py` - This file defines a model for turning CAST into AIR. It has state objects to track the state of processing CAST in `cast_to_air_visitor.py`. This structure represents the data flow graph we are generating from CAST.
* `automates/model_assembly/air.py` - This is the actual "AIR" class representation. It is mostly used to hold resulting data from `cast_to_air_visitor.py` using the models in `cast_to_air_model.py`. It holds serialization/deserialization methods for AIR which is useful.
* `networks.py` - Contains the GrFN (GroundedFunctionNetwork) structure. This GrFN class has code to turn AIR into a GrFN object in the `from_AIR` method. It also contains other GrFN classes such as Node types (Lambda, Literal, Variable), structure types (GrFNSubgraphs, GrFNLoopSubgraphs), and the code to execute GrFN (exists as `__call__` functions in the aforementioned classes).

### Useful scripts

* `scripts/program_analysis/cast_json_to_grfn.py` - Takes a CAST json file and turns it into GrFN.
* `scripts/program_analysis/run_gcc_to_grfn.py` - Takes c file(s) and runs it through the steps of generating CAST and turning it into GrFN. Note that you need the proper GCC version installed and the ast dump plugin compiled for this script to work.

## How CAST2GrFN works

There are two steps in the CAST to GrFN process. First, the CAST is passed through a cast visitor that generates AIR. AIR stands for "Automates Intermediate Representation" and acts as a data structure between CAST and GrFN that makes the transition from abstract syntax tree to data flow graph easier. Then, the AIR is used to generate GrFN.

The transition from cast to AIR happens in `cast_to_air_visitor.py`. The class inside of that file implements a CAST visitor. The visitor pattern helps when dealing with a tree as it allows us to have a single "visit" method than can take any type of CAST node and knows how to operate depending on the node type. So, if you look in that file, there will be many definitions of the visit method and each one takes a different type of CAST node and operates appropriately on it.

This visitor produces AIR. The model definition for this structure cant be found in `cast_to_air_model.py`. In general, the classes in that file are named `C2A*` where the * represents the particular item they are modeling. There are three main class interface types, `C2AVariable`, `C2ALambda` and `C2AContainerDef`, which have more specific sub type implementations. There is also the `C2AState` class which the `cast_to_air_visitor.py` file uses during its visit pass to track useful information.

A `C2AVariable` represents a particular instance of a variable from the CAST. So, if you have a variable `x` in your code/CAST that is assigned say three times, there would be three unique `C2AVariable` definitions for each version of the variable.
 
A class that implements `C2ALambda` represents a unit of work from the CAST that can be considered an independent unit of functionality. For instance, an expression `x * 2` would be represented as a `C2AExpressionLambda` or a function call lime `func(x)` would be represented as a `C2AContainerCallLambda`. Every `C2ALambda` has an identifier, input_variables, output_variables, and updated_variables.
* `identifier` is a unique way to identify the particular container
* `arguments` are a list of `C2AVariable` that need to be passed into this container
* `output_variables` are the list of `C2AVariable` that are output from the container
* `updated_variables` are the list of `C2AVariable` that are passed into the container, have mutable state, and are changed inside of the container.

For `C2AExpressionLambda`, they have an extra field `lambda_expr` which is a string holding the python code lambda that represents what's happening in the expression.

A class that implements a `C2AContainerDef` represents a block or unit of code from CAST. For instance, a function definition from code/CAST would be represented as a `C2AFunctionDefContainer` or a loop from code/CAST would be a `C2ALoopContainer`. Every `C2AContainerDef` has an identifier, arguments, output_variables, updated_variables, and a body.
* `identifier` is a unique way to identify the particular container
* `arguments` are a list of `C2AVariable` that need to be passed into this container
* `output_variables` are the list of `C2AVariable` that are output from the container
* `updated_variables` are the list of `C2AVariable` that are passed into the container, have mutable state, and are changed inside of the container.
* `body` is the list of `C2ALambda` that make up the container.

Once this AIR model has been created, it is passed to the `GroundFunctionNetwork.from_AIR()` method found in `networks.py`. This method transforms the AIR structure into a NetworkX graph that mimics the AIR structure. A few extra node types are added such as interface nodes at the start/end of containers and decision nodes for making control flow decisions.

## Execution

# Structures

## Loops

### CAST
![](https://i.imgur.com/EJmtY10.png)

CAST Loops are structured as above. They have two fields, the expression that controls execution and the list of nodes within the body of the loop.

### GrFN
![](https://i.imgur.com/ApiRL4L.jpg)

Above is the GrFN loop generated from the shown CAST. There are a few relevant pieces of structure in this GrFN.

1. Input Interface - 
2. Output Interface - 
3. Input Decision - 
4. Conditional Computation - 
5. Output Decision - 

### GrFN Execution


## Conditionals

### CAST

![](https://i.imgur.com/Uv917Ce.png)

CAST conditionals are structured as seen above. They have three fields, the expression controlling the if statement, the body of the statement, and an or else field. If there exists an elif clause, the or else field will have another if expression in it. If there is an else expression, the or else field will be the else block body.

### GrFN

![](https://i.imgur.com/y2LhkkL.jpg)

Above is the related GrFN for the earlier conditional CAST.

### GrFN Execution


