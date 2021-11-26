# Table of contents
1. [Text Reading and Alignment Pipeline](#pipeline)
   1. [Converting PDF files to text](#pipeline-pdf2text)
      1. [Overview](#pdf2text_overview)
      2. [Usage](#pdf2text_usage)
   2. [Extracting Events from Text](#pipeline-mentions)
      1. [Overview](#mentions_overview)
      2. [Usage](#mentions_usage)
         1. [Event Extraction](#mentionExtraction)
         2. [Rule Writing](#ruleWriting)
   3. [Grounding to Scientific Variables Ontology](#pipeline-svo)
      1. [Overview](#svo_overview)
      2. [Usage](#svo_usage)
   4. [Aligning Elements](#pipeline_align)
      1. [Overview](#align_overview)
      2. [Usage](#align_usage)
2. [Other Functionality](#other_func)
   1. [Webapp](#webapp)
   2. [Web service](#webservice)
      1. [Running with predefined entities](#predefined)

# Text Reading and Alignment Pipeline <a name="pipeline"></a>

<figure class="image">
  <img src="images/tr/alignmentVersion1.png" alt="Figure 1: Linked elements overview"><br>
  <a name="linkElementsFig"></a>
  <figcaption>Figure 1: Linked elements overview</figcaption>
</figure>


To contextualize the models lifted from source code, we have implemented a machine reading and alignment system that extracts model information from two sources: (a) the scientific papers and technical documents (further `document PDF`s) that describe a model of interest, from which we extract the variables, the definitions for those variables, and the parameter settings for the variables; and (b) the comments from the Fortran source code, from which we can extract the variables, variable definitions, and potentially the units. The system then aligns the information obtained from these two sources with the source code variables as well as equation variables extracted from the scientific papers with the use of our [equation reading system](https://github.com/ml4ai/automates/wiki/Equation-Detection-and-Decoding).

With the alignment pipeline, we align the following elements:

| Link Element   | Source             | Description          | Processing  | 
|:------------:|:-------------:|:-------------:|:-----:| 
| `text_var`     | document PDF | a variable extracted from free text| text reading, rule-based extraction | 
| `text_span`      | document PDF  | the description associated with the text variable | text reading, rule-based extraction |
| `equation_span` | document PDF | the LaTeX representation of the variable extracted from a document PDF formala | equation reading |
| `comment_span` | source code | the description associated with the source comment variable | text reading, rule-based extraction |
| `identifier` | source code | source code variable | program analysis |
| `svo_grounding` | Scientific Variable Ontology | the Scientific Variable Ontology concept associated with the variable | SPARQL endpoint |


Below, we provide an overview of the components of the pipeline along with usage instructions.

## Step 1: Convert PDFs to text <a name="pipeline-pdf2text"></a>


### Overview <a name="pdf2text_overview"></a>
As our text reading system works on plain text while most scientific publications come in the form of PDF files, we first perform PDF-to-text conversion using [Science Parse.](https://github.com/allenai/science-parse)

Science Parse produces a document with the full text of the publication along with some metadata, e.g., the year of publication, the list of authors, the document ID, etc. Currently, we extract events from three of these: the abstract, section headings, and section bodies. In the future, we hope to find a table reading tool---tables contain a lot of information presented in a concise and structured way, as compared to free text, which would make them useful input to the reading system we use. In addition, we hope to make use of the references section produced by Science Parse to connect in relevant information that isn't included in the current paper, and to  develop a more sophisticated system of using section headings (e.g., to focus on certain, more informative sections). 

As the PDF-to-text conversion process is always noisy, before extracting events, excessively noisy text (e.g., poorly converted tables) is filtered out using common sense heuristics (e.g., sentence length). 

Source comments come as plain text, so our text reading system can be applied to them directly after minor pre-processing (e.g., trimming each comment line). The system is readily available for the DSSAT-style comment blocks (#todo Paul or Clay, is that right?), but will need to be modified to read other types of comments. 

### Usage: <a name="pdf2text_usage"></a>

To perform the step, you need to have Science Parse running. Below are the two options of how to get Science Parse running.

#### Docker-compose

- `cd` to the directory `<automates_root>/text_reading/docker`
- Run the command `docker-compose up scienceparse`

#### Using Science Parse git repo

One option to do that is to clone the [Science Parse git repo](https://github.com/allenai/science-parse) and run the science-parse-server-assembly jar with the following command:

```
java -Xmx8g -jar science-parse-server-assembly-2.0.3.jar
```

With the Science Parse running, the conversion can then be done in bulk by running:

```
sbt 'runMain org.clulab.aske.automates.apps.ParsePdfsToJson <directory_containing_pdfs> <output_directory>'
```


## Step 2: Extract events from text <a name="pipeline-mentions"></a>

### Overview <a name="mentions_overview"></a>

We extract events from free text using the rule-based event extraction framework Odin (for details, see the associated [github Wiki](https://github.com/clulab/processors/wiki/ODIN-(Open-Domain-INformer)) and the [user manual](https://arxiv.org/abs/1509.07513). Extracted events are represented as Mentions objects that contain all the essential information about the event, including the text of the mention, the trigger<sup>+</sup> (if present), the arguments, and more. The number of arguments in each mention depends on the type of event extracted. The relations and events currently extracted are summarized in the table below:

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
<sup>+</sup> A trigger is a word or a phrase that is used in a rule-based system to signal the presence of an event of interest.


We apply this event extraction framework to reading the text of both scientific publications and source comments. Event extraction includes applying [Odin grammar rules](https://github.com/ml4ai/automates/tree/master/src/text_reading/src/main/resources/org/clulab/aske_automates/grammars) to free text and refining the produced Mentions using a set of [heuristics](src/text_reading/src/main/scala/org/clulab/aske/automates/OdinActions.scala) (e.g., expanding variable descriptions to complete phrases and filtering out apparent false positives). This document text reading produces two types of alignment elements: `text_var`, which is the `variable` argument of extracted `Definition` mentions (e.g., _LAI_, _Tmax_) and `text_span`, which is the `definition` argument of extracted `Definition` mentions (e.g., _leaf area index_, _maximum temperature_). In the future, we will expand the inventory of text-based link elements to include parameter settings (or constraints) and units, both of which we extract, but are not currently aligning.

Applying the event extraction framework to source comments, we extract comment definition mentions with two arguments: variable and definition, with the latter used as the `comment_span` element in the alignment pipeline. Source comments that we handle follow a standard pattern of `<variable name> <variable definition> (<optional unit>)`, so simple rules with basic heuristics (e.g., a variable cannot be a number) are currently sufficient; additionally, if source code variables are available in the input to the alignment pipeline, we only keep comment definitions whose variables overlap with the source code variables.

Extracting mentions from scientific publications is a relatively time-consuming step (#todo: time estimate), so it is done offline. Source comments tend to be sparse enough to allow for quick processing, which means that unlike text mentions, mentions from source comments can be extracted as part of running the full pipeline ([see the code here](https://github.com/ml4ai/automates/blob/b1f7061d5fe2e9b4e6259219c3e88b2469e99b41/src/text_reading/src/main/scala/org/clulab/utils/AlignmentUtils.scala#L65)).

### Usage: <a name="mentions_usage"></a>

#### Mention Extraction: <a name="mentionExtraction"></a>

To extract mentions from the json files we produced during Step 1, use the `/jsonDoc_to_mentions` endpoint. The endpoint takes as input a json object with the following structure:

* `'json' : <path to the json file produced by Science Parse>`.

To send requests via the endpoint, you need to have the webapp running (see more [here](#webapp)). You can extract mentions by using `CURL`:

```bash
> curl \
  --header "Content-type: application/json" \
  --request POST \
  --data '<input JSON object>' \
  http://localhost:9000/jsonDoc_to_mentions
```
Example of the data argument: `--data '{"json": "userDir/petpno_Penman.json"}'`

**NOTE:** Steps 1 and 2 can be done jointly by using the `pdf_to_mentions` endpoint, which requires that Science Parse is running and takes as input a JSON with the following parameter:
 * `pdf`: the path to the PDF file to process

```bash
> curl \
  --header "Content-type: application/json" \
  --request POST \
  --data '<input JSON file>' \
  http://localhost:9000/pdf_to_mentions
```

**Note**: an alternative way to extract mentions from PDFs is described [here. ](https://github.com/ml4ai/automates/blob/master/docs/documentation/TR-standalone-reading-instructions.md)

#### Rule Writing: <a name="ruleWriting"></a>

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

## Step 3 (optional): Ground extracted events to the Scientific Variable Ontology (SVO) <a name="pipeline-svo"></a>

### Overview <a name="svo_overview"></a>
Mentions extracted during Step 2 can be grounded to the [Scientific Variables Ontology](http://www.geoscienceontology.org/). We ground text variables (`text_var`s) to SVO concepts through the associated descriptions (`text_span`s) using string matching. We use the terms in the description for grounding to SVO because they, unlike short variable names, are expressed in natural language, which makes them less ambiguous and more likely to be present in the ontology (e.g., _leaf area index_ is present in the SVO, while _LAI_ is not).


### Usage: <a name="svo_usage"></a>

Querying the ontology is a time-consuming step and can be done in advance via the `\groundMentionsToSVO` endpoint by using `CURL` with the [webapp](#webapp) running and a JSON file with following structure as input:

* `"mentions"`: path to the serialized mention JSON file

```bash
> curl \
  --header "Content-type: application/json" \
  --request POST \
  --data '<path_to_json>' \
  http://localhost:9000/groundMentionsToSVO
```

Grounding to SVO can also be done during running the alignment pipeline with `groundToSVO` toggle set to `true`.

## Step 4: Align information from all the sources <a name="pipeline_align"></a>

### Overview <a name="align_overview"></a>
Currently, we produce the following alignments (see [Figure 1](#linkElementsFig)):

- Document equation (`equation_span`) -> document text span (`text_span`) (Link type 1):

  We align document text spans to the variables in the latex representation of the document equation, produced using computer vision-based [equation reading system](https://github.com/ml4ai/automates/wiki/Equation-Detection-and-Decoding). Once we have the predicted latex equation, we chunk it using heuristics to group tokens which are part of the same variable. Every chunk, which is a potential variable, is normalized by removing LaTeX control sequences (e.g., `E_\text{PEN}` -> `EPEN`) and replacing spelled-out Greek letters with unicode ('alpha' -> `α`). We then align the normalized chunk to extracted text variables through string edit distance.  Since we extracted the text variables in the context of their definitions, this essentially produces an alignment between the equation chunk and a text definition (i.e., `text_span`), e.g.:

  `E_\text{PEN}` (latex chunk) -> `EPEN` (normalized chunk) -> `EPEN` (text_var) -> `results of the Penman model` (text_span)

- Source code identifier (`identifier`) -> source code comment text span (`comment_span`) (Link type 2):

  Since source code identifiers and source code comments come from the same code base, they match exactly (case-insensitive). This mean we can align source code identifiers to source comment text spans by finding a comment definition mention whose variable argument matches the identifier exactly.

- Source code comment text span (`comment_span`) -> document text span (`text_span`) (Link type 3):

  The alignment is based on comparing _word embeddings_ from the words in the extracted definitions from free text and source code comments. Formally, each of the embeddings for the words in the description of a source code variable (`identifier`) are compared with each of the embeddings for the words in the definition of a text variable (`text_var`) using [cosine similarity](https://en.wikipedia.org/wiki/Cosine_similarity). The alignment score between the variables is the sum of (a) the average and (b) the maximum vector similarities, for a score
which ranges between [-2.0, 2.0] (from least similar to most similar). The intuition is that the alignment is based on the overall similarity as well as the single best semantic match.

- Document in-text variable (`text_var`) -> document text span (`text_span`) (Link type 4)

  We produce these two elements jointly as arguments from a definition mention, which means no additional alignment step is required.  

- Document in-text variable (`text_var`) -> SVO concept (`svo_grounding`) (Link type 5)

  We query the SVO ontology for each text mention, so no additional alignment step is required.  

With the exception of comment_span/text_span alignment, which includes both string edit distance and embedding-based similarity and is not currently normalized, elements are aligned using Levenshtein (string edit) distance and are normalized to range between 0 (no match) and 1 (perfect match).

### Usage: <a name="align_usage"></a>

The alignment pipeline can be run via the `/align` endpoint. It accepts a `POST` request and takes as input a JSON object which points to the input file:

* `pathToJson`: path to the input file

The input file is a JSON and and has the following elements:
* `toggles`: {`groundToSVO`: Boolean, `appendToGrFN`: Boolean}
* `arguments`: {`maxSVOgroundingsPerVar`: Int}
* `mentions`: the mentions extracted in Step 2 as a json object (required)
* `equations`: latex representations of the document equations produced by the equation reading system as an array of strings (optional)
* `source_code`: {`variables`: array of source code variable JSON objects produced by program analysis, `comments`: source comment JSON object produced by program analysis} (optional)
* `SVOgroundings`: SVO groundings produced by `/groundMentionsToSVO` endpoint as an array of JSON objects (optional)

Either all or some of the elements can be aligned. For any alignment to take place, either equations or source code have to be provided in the input json in addition to the required mentions.

# Other Functionality: <a name="other_func"></a>

## Webapp <a name="webapp"></a>

The webapp provides the most colorful, graphical, and perhaps easiest to understand output.
It can be started up directly from the command line in one fell swoop
```bash
> sbt webapp/run
```

To override the default project directory, use the `-Dapps.projectDir` flag:

```bash
> sbt -Dapps.projectDir=/local/path/to/automates webapp/run
```

`sbt` may take several minutes to bring up the application, especially the first time, as various
dependencies are downloaded and the reader itself is compiled.  Numerous logging messages should keep
you posted on the progress.

After starting the webapp, use a web browser to navigate to `localhost:9000`.  There you should
see something like this:

<img src="https://github.com/ml4ai/automates/blob/master/documentation/wiki_images/aske_tr_webapp.png" alt="webapp image" />

You can now submit texts for the AutoMATES reader to process.  Please note that the very first submission will
require extra time as lazily loaded parts of the system are initialized, but subsequent texts
will be processed much more quickly.

To eventually escape from `sbt`, you can stop the web server with Control-D and then quit the
program with `exit`.

## Web Service <a name="webservice"></a>
When the webapp is run, it exposes a web service at port `9000` via the `/process_text` endpoint. It accepts a `POST` request and requires JSON with the following parameter:

* `text`: the text you wish to submit for parsing by Eidos.

For example, we can use the Python `requests` library to interact with the web service with the following:

```python
import requests

text = """where LAI is the simulated leaf area index"""

webservice = 'http://localhost:9000'
res = requests.post('%s/process_text' %webservice, headers={'Content-type': 'application/json'}, json={'text': text})

json_dict = res.json()
```

Using `CURL` we can do the same with:

```bash
> curl \
  --header "Content-type: application/json" \
  --request POST \
  --data '{"text": "where LAI is the simulated leaf area index"}' \
  http://localhost:9000/process_text
```

#### Reading with predefined entities <a name="predefined_entities"></a>

Further, if you have a set of predefined entities (e.g., a gazetteer), you can pass them to the webservice as a list of strings and the reader will incorporate them.  

```bash
> curl \
  --header "Content-Type: application/json"  \
  --request POST \
  --data '{"text":"where rain is the average rainfall in the valley", "entities":["rain"]}' \
  http://localhost:9000/process_text
```

Variables found in this way will have the label `VariableGazetteer`.
