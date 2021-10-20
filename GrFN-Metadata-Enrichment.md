## Overview
GrFN metadata enrichment is the process of taking results from text reading and combining the extracted information into the relevant parts of a GrFN. This results in the different components of a GrFN (containers, variables, etc.) having metadata fields of different types associated to them. Every metadata object will have a field under  `"provenance" -> "method"` that indicates where the metadata came from. In this process, it will be filled in as `“TEXT_READING”`.

The core code for metadata enrichment of a GrFN is located in a few files: 
* `automates/model_assembly/linking.py`
* `automates/model_assembly/interfaces.py`
* `automates/model_assembly/text_reading_linker.py`
* `automates/model_assembly/metadata.py `

## How it works
There are a few input files that are required to do the metadata enrichment:

1) A GrFN with variables (example file: [SIR-simple—GrFN.json - Google Drive](https://drive.google.com/file/d/1E-zhIZeLg7T2E2npddBPUl4dqo5RWG4g/view?usp=sharing))
2) Source code comments file (example file: [SIR-simple—documentation.json - Google Drive](https://drive.google.com/file/d/1h8VGHle7bAHxUE1Atj8HFwDLKxzOkkRn/view?usp=sharing))
3) Documentation PDF related to code (example file: [ideal_sir_model_without_vital_dynamics.pdf - Google Drive](https://drive.google.com/file/d/1lexWCycLLTZq6FtQZ4AtBw30Bjeo5hRD/view?usp=sharing))
4) Equations file (example file: [ideal_sir_model_without_vital_dynamics-equations.txt - Google Drive](https://drive.google.com/file/d/1wmGm2-Y_14CyZASZD3z71Ltl1SVLjd7t/view?usp=sharing))

These four files are passed to the TR web app and produces and alignment file.  An alignment file is a JSON file holding links between entities from the four original files passed in. These links look like the following:

![](https://i.imgur.com/ewURZjx.jpg)

The code works 


## Running an example

## Relevant Scripts