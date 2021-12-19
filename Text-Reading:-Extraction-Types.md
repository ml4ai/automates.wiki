# Extraction Types (as of December, 2021)

Currently, we extract the following types of mentions:

Entities:
- [Identifier](https://github.com/ml4ai/automates/wiki/Text-Reading:-Extraction-Types#entities)
- [Location](https://github.com/ml4ai/automates/wiki/Text-Reading:-Extraction-Types#entities)
- [Date](https://github.com/ml4ai/automates/wiki/Text-Reading:-Extraction-Types#entities)
- [Model](https://github.com/ml4ai/automates/wiki/Text-Reading:-Extraction-Types#entities)
- [ModelComponent](https://github.com/ml4ai/automates/wiki/Text-Reading:-Extraction-Types#entities)
- [Parameter](https://github.com/ml4ai/automates/wiki/Text-Reading:-Extraction-Types#entities)
- [Measurements (Value, Unit)](https://github.com/ml4ai/automates/wiki/Text-Reading:-Extraction-Types#entities)
- [Filename](https://github.com/ml4ai/automates/wiki/Text-Reading:-Extraction-Types#entities)
- [Repository](https://github.com/ml4ai/automates/wiki/Text-Reading:-Extraction-Types#entities)
- String (#todo: not listed below. Need to add? @Masha & Sarah)
- Command (#todo: not listed below. Need to add? @Masha & Sarah)
- CommLineParameter (#todo: not listed below. Need to add? @Masha & Sarah)

Events:
- Description
- Parameter Setting
- UnitRelations
- Function
- Model Description
- Context / Contextualized Events
- DateEvent (# not included below, needs to add? @Masha)
- CommandSequence (# not included below, needs to add? @Masha & @Sarah)
- CommandLineParamValuePair (# not included below, needs to add? @Masha & @Sarah)
- MD_Context (# not included below, needs to add? @Masha & @Sarah)

In the following sections, we will explain each mention type with example sentences. To learn more about the overall workflow of Text Reading pipeline, see the associated [github Wiki](https://github.com/ml4ai/automates/wiki/Text-Reading-Overview#overview--1) and the [user manual](https://arxiv.org/abs/1509.07513). To see the rules used to extract these mention types, follow the link [here](https://github.com/ml4ai/automates/tree/master/automates/text_reading/src/main/resources/org/clulab/aske_automates/grammars).

## Entities
We extract various types of entities that are used as building blocks in event mention extractions. See below table for the examples.

<table>

  <tr>
    <th>Entity Label</th>
    <th>Example</th>
    <th>Extraction Example</th>

  </tr>
  <tr>
    <td>Identifier</td>
    <td>E0, Kcd, ETpm</td>
    <td><img src="images/tr/Identifier.png" alt="Identifier Image" width="500"/></td>
  </tr>
  <tr>
    <td>Location</td>
    <td>Burundi, Central African Republic, CAR</td>
    <td><img src="images/tr/Location.png" alt="Location Image" width="1300"/></td>
  </tr>
  <tr>
    <td>Date</td>
    <td>1 December 2013, 29 February 2016</td>
    <td><img src="images/tr/Date.png" alt="Date Image" width="700"/></td>
  </tr>
  <tr>
    <td>Model</td>
    <td>The Soil and Water Assessment Tool (SWAT) model</td>
    <td><img src="images/tr/Model.png" alt="Model Image" width="700"/></td>
  </tr>
  <tr>
    <td>ModelComponent</td>
    <td>test_sensitivity</td>
    <td><img src="images/tr/ModelComponent.png" alt="Model Component Image" width="800"/></td>
  </tr>
  <tr>
    <td>Parameter</td>
    <td>movechance</td>
    <td><img src="images/tr/Parameter.png" alt="Parameter Image" width="400"/></td>
  </tr>
  <tr>
    <td>Measurements (Value, Unit)</td>
    <td>7-10, days</td>
    <td><img src="images/tr/Measurements.png" alt="Measurement Image" width="150"/></td>
  </tr>
  <tr>
    <td>Filename</td>
    <td>run_TWIST.py</td>
    <td><img src="images/tr/Filename.png" alt="Filename Image" width="800"/></td>
  </tr>
  <tr>
    <td>Repository</td>
    <td>https://gitlab.pik-potsdam.de/twist/twist-global-model.git</td>
    <td><img src="images/tr/Repository.png" alt="Repository Image" width="400"/></td>
  </tr>
  </tr>

</table>
<br />


## Events
### Description Mentions

Description mentions capture the descriptions on the variables used in models. They are extracted by dependency or token rules using trigger words or patterns. See below for the examples.

ex1) **β** (variable) can be **interpreted** (trigger) as the **effective contact rate** (description).

<table>

  <tr>
    <th>Relation Label</th>
    <th>Arguments</th>
    <th>Example</th>

  </tr>
  <tr>
    <td>Description</td>
    <td>variable<br>description</td>
    <td><img src="images/tr/DescriptionExample.png" alt="Description Image" width="500"/></td>
  </tr>
  </tr>

</table>
<br />

* Description mention structure
<tr><img src="images/tr/DescriptionExtraction.png" alt="Description Extraction" width="500"/></tr>

<br />
<br />

#### Untangling description mentions with a conjunction

There are cases where variables and/or descriptions are given with a conjunction ("and"). In these cases, a post-process action is applied to entangle the conjunction and map the variable with the correct description. See below for the example.

ex2)**s1 and s2** (variables with a conjunction) are **parameters of a logistic curve** (description)

<table>

  <tr>
    <th>Relation Label</th>
    <th>Arguments</th>
    <th>Example</th>

  </tr>
  <tr>
    <td>ConjDescription</td>
    <td>variable<br>description</td>
    <td><img src="images/tr/ConjDescriptionExample.png" alt="ConjDescription Image" width="500"/></td>
  </tr>
  </tr>

</table>
<br />

* ConjDescription mention structure
<img src="images/tr/ConjDescriptionExtraction2.png" alt="ConjDescription Extraction1" width="650"/>
<br />
<br />
<img src="images/tr/ConjDescriptionExtraction1.png" alt="ConjDescription Extraction2" width="600"/>
<br />
<br />

### Parameter Setting Mentions

Parameter setting mentions extract a variable and its parameter value set by the model. It is extracted by either dependency or token rules with trigger words or patterns denoting parameter setting. See below for the example.

 ex1) EORATIO for maize simulations was hard-coded to 1.0 within DSSAT-CSM.

<table>

  <tr>
    <th>Relation Label</th>
    <th>Arguments</th>
    <th>Example</th>

  </tr>
  <tr>
    <td>ParameterSetting</td>
    <td>variable<br>value</td>
    <td><img src="images/tr/ParameterSettingExample.png" alt="ParameterSetting Image" width="650"/></td>
  </tr>
  </tr>

</table>
<br />

* ParameterSetting mention structure
<tr><img src="images/tr/ParameterSettingExtraction.png" alt="ParameterSetting Extraction" width="650"/></tr>

<br />
<br />

#### Parameter setting with value intervals

Parameter value can be an interval rather than a single number. There are separate rules for parameter setting with value intervals. When a parameter value is an interval, the interval might include or exclude the thresholds. This information is post-processed through an action and stored as an attachment to each mention. See below for the example.

<table>

  <tr>
    <th>Relation Label</th>
    <th>Arguments</th>
    <th>Example</th>

  </tr>
  <tr>
    <td>IntervalParameterSetting</td>
    <td>variable<br>valueLeast<br>valueMost</td>
    <td><img src="images/tr/IntervalParameterSettingExtraction.png" alt="IntervalParameterSetting Extraction" width="800"/></td>
  </tr>
  </tr>

</table>
<br />

* ParameterSetting mention structure
<tr><img src="images/tr/IntervalParameterSettingStructure.png" alt="IntervalParameterSetting Structure" width="800"/></tr>

<br />
<br />

### UnitRelations Mentions

UnitRelations Mentions are for connecting variables with their units. See below for the example.

#### Connecting parameter setting mentions with units




### Function Mentions

Function mentions capture the functional relations (including causations or correlations) between inputs and outputs. They are extracted by dependency rules that are written based on the syntactic patterns commonly found among functional relations and trigger words. See below for the example.

 ex1) **E0** (output) is calculated as the **product** (trigger) of **Kcd** and **ETpm** (inputs).

<table>

  <tr>
    <th>Relation Label</th>
    <th>Arguments</th>
    <th>Example</th>

  </tr>
  <tr>
    <td>Function</td>
    <td>input<br>output</td>
    <td><img src="images/tr/FunctionExample.png" alt="Definition Image" width="750"/></td>
  </tr>
  </tr>

</table>
<br />

* Function mention structure
<tr><img src="images/tr/FunctionExtraction.png" alt="Definition Extraction" width="600"/></tr>

<br />
<br />

* rule example (simplified for the demonstration purpose): # needed?? <br />

```
  name: product_of       # rule name
  label: Function        # label of the mention
  priority: ${priority}  # priority for this rule (can be set in "master.yml" file)
  type: dependency       # rule type (dependency or token)
  action: ${action}      # action applying to this rule (can be set in "master.yml" file, see below for the detailed explanations on actions)
  example: "Similar to equation 2, E0 is calculated as the product of Kcd and ETpm."# example sentence
  pattern: |
    trigger = [word = "product"] (?= "of") # trigger for this rule is the word "product" that is followed by "of"
    input:Phrase+ = nmod_of                # input argument is one or more phrase(s) that can be reached by "nmod_of" dependency relational path
    output:Phrase = <nmod_as nsubjpass     # output argument is a phrase that can be reached by incoming "nmod_as" and outgoing nsubjpass dependency relational path
```
#### Combining function fragments

In the example 1, all the function arguments (output and inputs) are given within the same sentence. However, there are cases where function arguments (input or output) are given in separate sentences. In these cases, they are extracted as function fragments in each sentence, and then combined into a single mention by a post-processing action. See below for the example.

ex2) **Rn** (output) depends on **RS**, but also on **T** and **RH** (inputs). The only additional parameter appearing in the suggested formula is the **extraterrestrial radiation** (another input), RA.

* Combined function mention structure
<img src="images/tr/CombineFunctionExample.png" alt="Combined Function Extraction" width="1000"/>
<br />
<br />

Example 2 shows a case where additional input (_extraterrestrial radiation_ here) is given in a separate sentence. In cases like this, function fragments are combined with the function mention found within the closest vicinity (i.e. mention from the first sentence in the example 2) to form a complete function mention.

### Model Descriptions

Model description mentions (labelled as "ModelDescr") are extracted to capture the descriptions of the models (i.e., purpose, capability, characteristic, and etc.). They are extracted by dependency or token rules with trigger words associated with model descriptions. When the mentions are describing the limitations of the model, they are separately labelled as "ModelLimitation" to show their distinct nature. Show below for the example. 

ex1) **The Soil and Water Assessment Tool (SWAT) model** (modelName) **is** (trigger) a **robust watershed modeling tool** (modelDescr).

ex2) The major **limitation** (trigger) of **MWSWAT** (modelName) was its **reduced capability in larger water-sheds** (modelDescr).

<table>

  <tr>
    <th>Relation Label</th>
    <th>Arguments</th>
    <th>Example</th>

  </tr>
  <tr>
    <td>Model Description</td>
    <td>modelName<br>modelDescr</td>
    <td><img src="images/tr/ModelDescrExample.png" alt="ModelDescr Image" width="850"/></td>
  </tr>
  <tr>
    <td>Model Limitation</td>
    <td>modelName<br>modelDescr</td>
    <td><img src="images/tr/ModelLimitationExample.png" alt="ModelLimit Image" width="850"/></td>
  </tr>
  </tr>

</table>
<br />

* Model Description mention structure
<tr><img src="images/tr/ModelDescrStructure.png" alt="ModelDescr Structure" width="800"/></tr>

<br />

#### Resolving model name coreference

There are cases where models are referred by anaphoric phrases (i.e., it, they, the model, and etc.) instead of their names. In cases like these, anaphoric phrases are resolved to the preceding model names by a post-processing action. See below for the example.

ex3) **The Soil and Water Assessment Tool (SWAT) model** (modelName) is a robust watershed modeling tool. **This** (anaphor to be resolved) **allows for** (trigger) **more realistic simulation of the soil water profile** (modelDescr) and **application of excess irrigation for leaching salts** (modelDescr).

* Structure of Model Description mention with Coreference Resolution
<tr><img src="images/tr/ModelDescrWithCoreferenceResolution.png" alt="ModelDescr Coreference Resolution" width="800"/></tr>

### Context Mentions
Context mentions capture various contextual information. They are usually adverbial clauses or relative clauses containing temporal information, locational information, or conditional information. See below for the example.

ex1) **After the latent period ends** (context), the individual enters the class I.

<table>

  <tr>
    <th>Relation Label</th>
    <th>Arguments</th>
    <th>Example</th>

  </tr>
  <tr>
    <td>Context</td>
    <td>context</td>
    <td><img src="images/tr/ContextExample.png" alt="Context Image" width="500"/></td>
  </tr>
  </tr>

</table>
<br />

* Context mention structure
<tr><img src="images/tr/ContextStructure.png" alt="Context Structure" width="400"/></tr>

<br />

#### Contextualizing event mentions

Some event mentions (i.e., function mentions, parameter setting mentions) can be contextualized with the context mentions. Context mentions are associated with other event mentions either through rules (in "contextualizedEvents.yml") or through token interval overlap. They are turned into attachments by post-processing actions and attached to the event mentions that they are associated with. See below for the examples.

ex2) **If E and T data are unavailable** (context), **values of SKc from 0.5 to 0.7** (parameter setting) are recommended.

* Structure of contextualized event mention
<tr><img src="images/tr/ContextualizedEvent.png" alt="Contextualized Event" width="800"/></tr>

### Command / CommandLineArg
...