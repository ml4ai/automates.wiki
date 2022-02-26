# Extraction Framework

We extract entities and events from free text using the rule-based event extraction framework Odin (for details, see the associated [github Wiki](https://github.com/clulab/processors/wiki/ODIN-(Open-Domain-INformer)) and the [user manual](https://arxiv.org/abs/1509.07513). Extracted entities and events are represented as Mentions objects that contain all the essential information about the entity and the event, including the text of the mention, the trigger<sup>+</sup> (if present), the arguments, and more. The number of arguments in each mention depends on the type of event extracted. The explanations on the entities and events currently extracted can be found on this [page](https://github.com/ml4ai/automates/wiki/Text-Reading:-Extraction-Types#extraction-types-as-of-december-2021). We apply this extraction framework to reading the text of scientific publications, source comments, and model documents (i.e., READMEs). 

Extraction framework includes the following components:

- [Engines](https://github.com/ml4ai/automates/wiki/Text-Reading:-Extraction-Framework#engines)
- [Odin grammar rules](https://github.com/ml4ai/automates/wiki/Text-Reading:-Extraction-Framework#odin-grammar-rules)
- [Odin Actions](https://github.com/ml4ai/automates/wiki/Text-Reading:-Extraction-Framework#odin-actions)
- [Expansion handler](https://github.com/ml4ai/automates/wiki/Text-Reading:-Extraction-Framework#expansion-handler)
- [Attachments](https://github.com/ml4ai/automates/wiki/Text-Reading:-Extraction-Framework#attachments)
- [Serialization](https://github.com/ml4ai/automates/wiki/Text-Reading:-Extraction-Framework#serialization)

In the following sections, each of these components would be explained in detail.

<sup>+</sup> A trigger is a word or a phrase that is used in a rule-based system to signal the presence of an event of interest.


## Engines

There are three types of engines within the extraction framework. 
 - [TextEngine](https://github.com/ml4ai/automates/wiki/Text-Reading:-Extraction-Framework#textengine)
 - [MarkdownEngine](https://github.com/ml4ai/automates/wiki/Text-Reading:-Extraction-Framework#markdownengine)
 - [CommentEngine](https://github.com/ml4ai/automates/wiki/Text-Reading:-Extraction-Framework#commentengine)

In order to switch between engines for different types of extraction, you will need to update the ReaderType found on line 1 of `automates/automates/text_reading/src/main/resources/application.conf`. Set `ReaderType` to the engine you would like to use (from the available options listed). 

### TextEngine
The TextEngine contains rules used for extracting information from scientific publications. The rules match:
 - [Entities](https://github.com/ml4ai/automates/wiki/Text-Reading:-Extraction-Types#entities)
   - Locations
   - Dates
   - Units
   - Models
   - Filenames
   - Repositories
 - Events
   - [Descriptions](https://github.com/ml4ai/automates/wiki/Text-Reading:-Extraction-Types#description-mentions)
   - [Parameter Settings](https://github.com/ml4ai/automates/wiki/Text-Reading:-Extraction-Types#parameter-setting-mentions)
   - [Unit Relations](https://github.com/ml4ai/automates/wiki/Text-Reading:-Extraction-Types#unitrelations-mentions)
   - [Functions](https://github.com/ml4ai/automates/wiki/Text-Reading:-Extraction-Types#function-mentions)
   - [Model Descriptions](https://github.com/ml4ai/automates/wiki/Text-Reading:-Extraction-Types#model-descriptions)
   - [Context](https://github.com/ml4ai/automates/wiki/Text-Reading:-Extraction-Types#context-mentions)
   - [Date Events](https://github.com/ml4ai/automates/wiki/Text-Reading:-Extraction-Types#dateevent-mentions)

### MarkdownEngine
The MarkdownEngine contains rules used to extract information from and about commands from model documents (i.e., READMEs). The rules match:
 - [Entities](https://github.com/ml4ai/automates/wiki/Text-Reading:-Extraction-Types#entities)
   - Filenames
   - Repositories
   - Commands
   - Command Line Parameters
 - Events
   - [Command Line Parameter-Value Pairs](https://github.com/ml4ai/automates/wiki/Text-Reading:-Extraction-Types#commandlineparamvaluepair-mentions)
   - [Command Sequences](https://github.com/ml4ai/automates/wiki/Text-Reading:-Extraction-Types#commandsequence-mentions)
   - [Markdown Context](https://github.com/ml4ai/automates/wiki/Text-Reading:-Extraction-Types#mdcontext-mentions)

### CommentEngine
The CommentEngine contains rules used to extract information from source comments. The rules match:
 - [Identifiers](https://github.com/ml4ai/automates/wiki/Text-Reading:-Extraction-Types#entities)
   - [Descriptions](https://github.com/ml4ai/automates/wiki/Text-Reading:-Extraction-Types#description-mentions)
   - [Units](https://github.com/ml4ai/automates/wiki/Text-Reading:-Extraction-Types#entities)


## Odin grammar rules

The rule-writing framework is flexible. It allows the user to extract events with multiple arguments, use dependency graphs or surface patterns, add constrains to extractions using regular expressions, incorporate previously extracted events, and more. As a gentle introduction, here we provide two examples of the rules we use in our reading system (see all the rules [here](https://github.com/ml4ai/automates/tree/master/src/text_reading/src/main/resources/org/clulab/aske_automates/grammars)). 

An example of a dependency-based rule:

```
  - name: var_cop_definition                        #has to be unique
    label: Definition                               #the event label
    priority: Int                                   #shows the order in which rules (or rule batches) are going to be applied 
    type: dependency                                 #rule based on a dependency graph
    example: "LAI is the actual leaf area index"
    action: ${action}                                #an action (or a heuristic) to apply after the event is extracted with a rule to filter out undesired output 
    pattern: |
      trigger = [lemma="be"]                         #a word/lemma/pos-tag that is indicative of the event 
      variable:Concept = (<cop /${agents}/ | <cop <dep appos ) [!entity = /NUMBER|B-unit/ & !word = "=" & !word = ","] #<argument 1>:<the type of entity the argument can be>; the argument can be reached through the dependency relation paths 
      definition: Concept = <cop (?! case) nmod_for? compound? [!entity = /NUMBER|B-unit/] #argument 2
```
The rule extracts a Definition event with two arguments: variable (here _LAI_) and definition (here _leaf area index_).

An example of a token-based rule:

```
  - name: var_definition
    label: Definition
    priority: Int
    type: token
    example: "EEQ Equilibrium evaporation (mm/d)"
    pattern: |
       @variable:Variable (?<definition> [word = /.*/ & !tag="-LRB-"]+) 

```

This rules is used to extract events from source code comments. Here, we extract a definition event that includes two arguments: a previously extracted <sup>1</sup>  Variable (here _EEQ_), which will be the `variable` argument, and a previously unseen <sup>2</sup>  definition (here _Equilibrium evaporation_). 

<sup>1</sup> following the pattern: ```@<arg_name>:<Label_of_previously_found_Mention>```

<sup>2</sup> the syntax to assign a label to a pattern: `(?<label> pattern)`

### Rule priority

Rules are not applied simultaneously, but are applied in a fixed order. This order (or priority) can be set either directly in each rule or in the master file, considering the interactions among the rules. Below shows the places where rule priority can be set.

- Priority setting within each rule

```
 - name: duration
   label: Unit
   priority: ${priority} # Here, the priority can be set directly as a number or as a template string (${priority}) and get the value from master file (example shown below) 
   type: token
   example: "It's been 7-10 days."
   pattern: |
     (?<= [tag = "CD"]) [entity="DURATION" & !chunk = "O"]
```

- Priority setting in master file

```
  - import: "org/clulab/aske_automates/grammars/units.yml"
    vars:
      priority: 7 # this means that the rules in the units.yml file are applied in the 7th order. 
```

## Odin Actions

Odin Actions are Scala methods used to refine the mentions extracted by the Odin grammar rules. These actions can modify the mention structures, filter out erroneous or redundant mentions, add attachments to mentions, or create new mentions. Below shows an example of a simple action.

- Odin Action example

```
  def filterTooLongParam(mentions: Seq[Mention], state: State = new State()): Seq[Mention] = {
    # This action filters out any mention that are too long
    # The name of the action, its parameters (mentions, state), and its return type is specified as the above.
    val filtered_output = mentions.filter(m => m.text.length < 40) # The length of the parameter should be less than 40.
    filtered_output # returned output
  }
```

These actions can be applied in multiple places; They can be applied directly in each rule, or in the master file, or in the OdinEngine file (with in the `extractFrom` method).

To see the full actions currently used, follow the link [here](https://github.com/ml4ai/automates/blob/master/automates/text_reading/src/main/scala/org/clulab/aske/automates/OdinActions.scala). To learn more about the Odin Actions, refer to the section 6 ("Advanced: Customizing Rule Output with Actions") in the [user manual](https://arxiv.org/abs/1509.07513).

## Expansion handler

Expansion handler is used to complement the incomplete mention arguments. It allows mention arguments to be expanded if it is linked with other tokens through a "valid" dependency relation. This "validity" of dependency relation can be specified in the object `ExpansionHandler` using the regular expression. The example below shows how the expansion works.

- Before the expansion

<tr><img src="images/tr/BeforeExpansionExample.png" alt="Before Expansion" width="700"/></tr>
<br />
<br />

- After the expansion

<tr><img src="images/tr/AfterExpansionExample.png" alt="After Expansion" width="700"/></tr>
<br />
<br />

In the example above, the `output` argument "severity" is expanded to "severity of the pandemic", as the tokens "severity" and "pandemic" are linked through a valid dependency relation (nmod_of).

The valid set of dependency relations differ among the mention types. This difference is marked as `expansionType`. Currently, there are three `expansionTypes`: `standard`, `function`, and `modelDescr`. Function mentions and ParameterSetting mentions fall under the `function` type, and ModelDescription mentions fall under the `modelDescr` type. All the other mentions are the `standard` type. To see the full features of Expansion handler, follow the link [here](https://github.com/ml4ai/automates/blob/master/automates/text_reading/src/main/scala/org/clulab/aske/automates/actions/ExpansionHandler.scala).

## Attachments

There is information that is useful, but cannot be stored in mention structure. This information can be turned into a `ujson.Value` and stored as attachments to the mentions. For instance, context information can be provided as attachments to some types of mentions. Also, the inclusiveness/exclusiveness of the threshold in `IntervalParameterSetting` mention is provided as an attachment. See below for the examples demonstrating such cases.

- Context attachment example

<tr><img src="images/tr/ContextualizedEvent.png" alt="Context attachment" width="700"/></tr>
<br />
<br />

- IntervalParameterSetting attachment example

<tr><img src="images/tr/IntervalParameterSettingStructure.png" alt="IntervalParameterSetting attachment" width="700"/></tr>
<br />
<br />

## Serialization

We serialize (save to file) and deserialize (load) mentions using [Automates JSON Serializer](https://github.com/ml4ai/automates/blob/master/automates/text_reading/src/main/scala/org/clulab/aske/automates/serializer/AutomatesSerializer.scala), which is a [ujson](https://www.lihaoyi.com/post/uJsonfastflexibleandintuitiveJSONforScala.html) implementation of [Processors Json Serializer](https://github.com/clulab/processors/blob/master/main/src/main/scala/org/clulab/serialization/json/JSONSerializer.scala), modified to account for some changes in mention structure and handle attachments. 