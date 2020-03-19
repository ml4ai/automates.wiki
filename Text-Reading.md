### Webapp

The webapp provides the most colorful, graphical, and perhaps easiest to understand output.
It can be started up directly from the command line in one fell swoop
```bash
> sbt webapp/run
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

### Web Service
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

#### Reading with predefined entities

Further, if you have a set of predefined entities (e.g., a gazetteer), you can pass them to the webservice as a list of strings and the reader will incorporate them.  

```bash
> curl \
  --header "Content-Type: application/json"  \
  --request POST \
  --data '{"text":"where rain is the average rainfall in the valley", "entities":["rain"]}' \
  http://localhost:9000/process_text
```

Variables found in this way will have the label `VariableGazetteer`.


#### Grounding mentions to the Scientific Variables Ontology 

Mentions extracted with the `process_text` endpoint described above can be grounded to the Scientific Variables Ontology (http://www.geoscienceontology.org/). Currently, SVO grounding is based on string matching. You can ground mentions by using `CURL` with the webapp running:

```bash
> curl \ 
  --header "Content-type: text/plain" \
  --request POST \
  --data '<mentions_json_string>' \
  http://localhost:9000/groundMentionsToSVO
```

To make the post request, replace the `<mentions_json_string>` placeholder with the json string produced by the `process_text` endpoint. The (stringified) json has to have the 'documents' and 'mentions' keys to run correctly (the endpoint takes care of that). 

