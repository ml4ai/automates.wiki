# Extraction Types (work in progress)

Currently, we extract the following types of mentions:

Entities:
- Identifiers
- Values
- Units
- Models (model names, components, parameters)

Events:
- Description
- Parameter Setting
- Function
- Model Description
- Context / Contextualized Events

In the following sections, we will explain each mention type and the related extraction processes (rules, actions, expansion handler).
To learn more about the overall workflow of Text Reading pipeline, see the associated [github Wiki](https://github.com/ml4ai/automates/wiki/Text-Reading-Overview#overview--1) and the [user manual](https://arxiv.org/abs/1509.07513).

## Entities
### Identifiers

## Events
### Function Mentions

<table>

  <tr>
    <th colspan=4>Mentions</th>
  </tr>
  <tr>
    <th>Relation Label</th>
    <th>Arguments</th>
    <th>Example</th>

  </tr>
  <tr>
    <td>Definition</td>
    <td>variable<br>definition</td>
    <td><img src="images/tr/DefinitionExample.png" alt="Definition Image" width="350"/></td>



  </tr>
  <tr>
    <td>Unit</td>
    <td>variable<br>unit</td>
     <td><img src="images/tr/UnitExample.png" alt="Unit Image" width="250"/></td>
  </tr>
  <tr>
    <td>Parameter Setting</td>
    <td>variable<br>value</td>
    <td><img src="images/tr/ParamSettingExample.png" alt="Parameter Setting Image" width="600"/></td>
  </tr>
  <tr>
    <td>Parameter Setting Interval</td>
    <td>variable<br>valueMost<br>valueLeast</td>
    <td><img src="images/tr/ParamSettingIntervalExample.png" alt="Parameter Setting Interval Image" width="500"/></td>
  </tr>

  </tr>

</table>

As denoted by its name, function mentions capture the functional relations (including causations or correlations) between the inputs and outputs. Function mentions are extracted by dependency rules that are written based on the syntactic patterns commonly found among functional relations and trigger words. See below for the example.

  ex1) **E0** (output) is calculated as the **product** (trigger) of **Kcd** and **ETpm** (inputs).

```
- rule example (simplified for the demonstration purpose):
  name: product_of       # rule name
  label: Function        # label of the mention
  priority: ${priority}  # priority for this rule (can be set in "master.yml" file)
  type: dependency       # rule type (dependency or token)
  action: ${action}      # action applying to this rule (can be set in "master.yml" file, see below for the detailed explanations on actions)
  example: "Similar to equation 2, E0 is calculated as the product of Kcd and ETpm."# example sentence
  pattern: |
    trigger = [word = "product"] (?= "of") # trigger for this rule is the word "product" that is followed by "of"
    input:Phrase+ = nmod_of                # input argument is one or more phrase(s) that can be reached by "nmod_of" dependency relational path
    output:Phrase = <nmod_as nsubjpass
```

In the example 1, all the function arguments (output and inputs) are given within the same sentence. However, there are cases where function arguments (input, output) are given in separate sentences. In these cases, they are extracted as function fragments in each sentence, and then combined into a single mention by a post-processing action. (see example 2)

ex2) **Rn** depends on **RS**, but also on **T** and **RH**. The only additional parameter appearing in the suggested formula is the **extraterrestrial radiation**, RA.

Example 2 shows a case where additional input (function fragment) is given in a separate sentence. In cases like this, function fragments are combined with the function mention (i.e. first mention in the figure below) found within the closest vicinity to form a complete function mention (i.e. second mention in the figure below).

#### related actions
  - filterFunction: short explanations...
  - filterOutputOverlaps: 
  - filterInputOverlaps: 
  - filterFunctionArgs: 
  - processFunctions: 
  - combineFunctions: 

#### expansion handler type: "function" # explanation on expansion handler needed??

## Model Descriptions

## Context Mentions