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

There are two steps in the CAST to GrFN process. First, the CAST is passed through a cast visitor that generates AIR. AIR stands for "Automates Intermediate Representation" and acts as a data structure between CAST and GrFN that makes the transition easier.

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


