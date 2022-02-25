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
- [Command](https://github.com/ml4ai/automates/wiki/Text-Reading:-Extraction-Types#entities)
- [CommLineParameter](https://github.com/ml4ai/automates/wiki/Text-Reading:-Extraction-Types#entities)

Events:
- [Description](https://github.com/ml4ai/automates/wiki/Text-Reading:-Extraction-Types#description-mentions)
- [Parameter Setting](https://github.com/ml4ai/automates/wiki/Text-Reading:-Extraction-Types#parameter-setting-mentions)
- [UnitRelations](https://github.com/ml4ai/automates/wiki/Text-Reading:-Extraction-Types#unitrelations-mentions)
- [Function](https://github.com/ml4ai/automates/wiki/Text-Reading:-Extraction-Types#function-mentions)
- [Model Description](https://github.com/ml4ai/automates/wiki/Text-Reading:-Extraction-Types#model-descriptions)
- [Context](https://github.com/ml4ai/automates/wiki/Text-Reading:-Extraction-Types#context-mentions)
- [DateEvent](https://github.com/ml4ai/automates/wiki/Text-Reading:-Extraction-Types#dateevent-mentions)
- [CommandLineParamValuePair](https://github.com/ml4ai/automates/wiki/Text-Reading:-Extraction-Types#commandlineparamvaluepair-mentions)
- [CommandSequence](https://github.com/ml4ai/automates/wiki/Text-Reading:-Extraction-Types#commandsequence-mentions)
- [MD_Context](https://github.com/ml4ai/automates/wiki/Text-Reading:-Extraction-Types#mdcontext-mentions)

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
  <tr>
    <td>Command</td>
    <td>python, run_twist.py, git, docker, etc.</td>
    <td><img src="https://user-images.githubusercontent.com/34466941/155817731-789cfad6-746d-4069-8571-4987e1bf5cb6.png" alt="Command Image" width="200"/></td>
  </tr>
  <tr>
    <td>CommLineParameter</td>
    <td>--crop</td>
    <td><img src="https://user-images.githubusercontent.com/34466941/155816371-fae07b16-efb2-4006-8952-a69db84fd787.png" alt="Parameter Image" width="200"/></td>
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

<table>

  <tr>
    <th>Relation Label</th>
    <th>Arguments</th>
    <th>Example</th>

  </tr>
  <tr>
    <td>UnitRelation</td>
    <td>variable<br>unit</td>
    <td><img src="images/tr/UnitRelationExample.png" alt="UnitRelation Image" width="400"/></td>
  </tr>
  </tr>

</table>
<br />

* UnitRelation mention structure
<tr><img src="images/tr/UnitRelationExtraction.png" alt="UnitRelation Extraction" width="650"/></tr>

<br />
<br />

#### Connecting other mention types (i.e., Parameter setting, Description) with units

Other mention types, such as ParameterSetting mentions or Description mentions, can be connected with Units given in the same sentence. If there is a mention type where a unit can be connected to, a post-processing action is applied to connect those two mentions through creating a new mention type ("ParamAndUnit" type). See below for the example.

<table>

  <tr>
    <th>Relation Label</th>
    <th>Arguments</th>
    <th>Example</th>

  </tr>
  <tr>
    <td>ParamAndUnit</td>
    <td>variable<br>unit<br>description<sup>+</sup></td>
    <td><img src="images/tr/ParamAndUnitExample.png" alt="ParamAndUnit Image" width="500"/></td>
  </tr>
  </tr>

</table>
<br />

* ParamAndUnit mention structure
<tr><img src="images/tr/ParamAndUnitExtraction.png" alt="ParamAndUnit Extraction" width="500"/></tr>

<br />
<br />
<sup>+</sup> This third argument is not a fixed one. It can be either description or value, depending on the mention type that the unit is connected to. 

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

### DateEvent mentions

We extract a limited number of Date/Event mentions, where we indicate what events occurred on a given date. The argument indicating the event that occurred is labeled "subj" (as in grammatical subject) and the predicate argument is indicated with the label "verb". 

<table>

  <tr>
    <th>Relation Label</th>
    <th>Arguments</th>
    <th>Example</th>

  </tr>
  <tr>
    <td>DateEvent</td>
    <td>subj, verb (the date is the trigger)</td>
    <td><img src="images/tr/DateEvent.png" alt="date event example" width="500"/></td>
  </tr>
  </tr>

</table>
<br />

Text of the event can be assembled by combining the text of the two relevant arguments, e.g. like [here](https://github.com/ml4ai/automates/blob/3bb996be27e9ee9f99e931b885707dae2c2ac567/automates/text_reading/src/main/scala/org/clulab/aske/automates/apps/ExtractAndAssembleMentionEvents.scala#L204):

```m.arguments("subj").head.text + " " + m.arguments("verb").head.text```

<br/>

### CommandLineParamValuePair Mentions

`CommandLineParamValuePair` events are extracted given the existence of a [CommLineParameter](https://github.com/ml4ai/automates/wiki/Text-Reading:-Extraction-Types#entities) that is followed by an argument. The parameter and value make up the pair.
<table>

  <tr>
    <th>Relation Label</th>
    <th>Arguments</th>
    <th>Example</th>
  </tr>
  <tr>
    <td>CommandLineParamValuePair</td>
    <td>CommLineParameter</td>
    <td><img src="https://user-images.githubusercontent.com/34466941/155811563-838690b0-6a43-4181-8009-b32d691e6973.png" alt="CommandLineParamValuePair example" width="250"/></td>
  </tr>
</table>
<br />

### CommandSequence Mentions

CommandSequences are extracted as events with two components: `Command`s and `commandArgs` (arguments). The command arguments are also made up of two linked components - parameters and values. `CommandSequence` events are enriched with these extractions based on overlapping mention spans in post-processing. See an example of this below: the trigger word denoting a `Command`, in this example: "python", is used to identify everything after it on the line as a `CommandSequence`. It is linked to the following arguments to the command, such as the filename to be run, the parameter-value pairs, etc. The rules are identifying "crop" as a parameter and "Wheat" as the argument to that parameter.
<table>

  <tr>
    <th>Relation Label</th>
    <th>Arguments</th>
    <th>Example</th>

  </tr>
  <tr>
    <td>CommandSequence</td>
    <td>Command</td>
    <td><img src="https://user-images.githubusercontent.com/34466941/155807088-d986d5aa-bb16-47c8-aaff-40cd4a6398ef.png" alt="CommandSequenceExample" width="500"/></td>
  </tr>
  </tr>

</table>
<br />

### MDContext Mentions

Some `MDContext` mentions (short for 'Markdown Context') are extracted with the intention of matching relevant parameters with optional values to provide context to commands in code blocks. Due to the nature of these rules, matches may be inconsistent. For use example, if a line in a markdown file contained: `- Wheat: 'RUS', 'UKR', 'KAZ', 'RUS,UKR' or 'RUS,UKR,KAZ'` the MDContext mention would match `Wheat` as the parameter and the string (in this example) values following the `:` as values corresponding to that parameter. 
<table>

  <tr>
    <th>Relation Label</th>
    <th>Arguments</th>
    <th>Example</th>

  </tr>
  <tr>
    <td>MDContext</td>
    <td>parameter<br/>value</td>
    <td><img width="600" alt="MDContext example" src="https://user-images.githubusercontent.com/34466941/155817303-32049a9c-e688-4f90-9f22-91353c7b1dcc.png"></td>
  </tr>

</table>

