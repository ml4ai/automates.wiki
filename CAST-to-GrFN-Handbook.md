# CAST to GrFN Code

## File Locations

* `cast.py` - Contains the main CAST class that holds the cast node structure and helper methods.
* `cast/model/*.py` - CAST node data model. Outlined here: TODO
* `networks.py` - Contains the GrFN (GroundedFunctionNetwork) structure. It also contains other GrFN classes such as Node types (Lambda, Literal, Variable), structure types (GrFNSubgraphs, GrFNLoopSubgraphs), and the code to execute GrFN (exists as `__call__` functions in the aforementioned classes).


## How it works

There are two steps in the CAST to GrFN process. First, the CAST is passed through a cast visitor that generates AIR. AIR stands for "Automates Intermediate Representation" and acts as a data structure between CAST and GrFN that makes the transition easier.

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


