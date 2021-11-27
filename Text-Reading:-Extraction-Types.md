# Extraction Types 

Currently, we extract the following types of mentions:

Entities:
- Identifier
- Values
- Unit
- Model (Model names, components, parameters)

Events:
- Description
- Parameter Setting 
- Function
- Model Description
- Context

## Function Mentions (work in progress)

Function mentions are extracted by dependency rules that are written based on the syntactic patterns commonly found among functional relations and trigger words. See below for the example.

ex1) **E0** (output) is calculated as the **product** (trigger) of **Kcd** and **ETpm** (inputs).

In this example, all the function arguments (output and inputs) are given within the same sentence.

However, there are some cases where function arguments (input, output) are given in separate sentences. In these cases, they are extracted as function fragments in each sentence, and then combined into a single mention by a post-processing method. (see ex2)

ex2) **Rn** depends on **RS**, but also on **T** and **RH**. The only additional parameter appearing in the suggested formula is the **extraterrestrial radiation**, RA.

Example 2 shows a case where additional input (function fragment) is given in a separate sentence. In cases like this, function fragments are combined with the function mention (i.e. first mention in the figure below) found within the closest vicinity to form a complete function mention (i.e. second mention in the figure below).





## Context Mentions