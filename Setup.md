# Text Reading

## Dependencies:

### Regextools:

1. Clone the repo: `https://github.com/lum-ai/regextools`. To do this using HTTPS, run the following command from the terminal:

   ```git clone https://github.com/lum-ai/regextools.git```

2. Switch to the repo you just cloned:

   ```cd regextools```

3. Run the following command to import the tool:

   ```sbt publishLocal```


### Python dependencies

1. [SPARQLWrapper](https://pypi.org/project/SPARQLWrapper/):

   ```pip install SPARQLWrapper```

#TODO: there may be more python dependencies that have to be installed 

## Editing the config file:

For [text reading and alignment pipeline](https://github.com/ml4ai/automates/wiki/Text-Reading) to successfully run, you need to specify several paths in the configuration file ([application.conf](https://github.com/ml4ai/automates/blob/master/src/text_reading/src/main/resources/application.conf)). Update these fields with the paths on your machine:

`grounding.sparqlDir` - path to the directory containing the code required to ground Mentions to the Scientific Variable Ontology using [SPARQLWrapper](https://pypi.org/project/SPARQLWrapper/).

`alignment.w2vPath` - path to the word embedding file (see details in #w2vec)). 

You can update the other paths in the config file as needed, e.g., update the `apps.inputDirectory` and `apps.outputDirectory` if you wish to use any of the apps [here.](https://github.com/ml4ai/automates/tree/master/src/text_reading/src/main/scala/org/clulab/aske/automates/apps)

## Word vectors <a name="w2vec"></a>

For some of the functionality of the text reading and alignment pipeline, you will need to use pretrained word embeddings. You can use your own or use pretrained embeddings available for download, e.g., [GloVe vectors](https://nlp.stanford.edu/projects/glove/). 

To prepare the vectors for the use with our pipeline, please append a header with this format `<num_of_tokens><\s><size_of_embedding>`, e.g., `6B 50`. Embedding files can be hard to open with many editors due to their size, so consider using Vim to add the heading to your embedding file. 

**Note:** using different word embeddings may slightly change the outputs of the alignment pipeline. 





