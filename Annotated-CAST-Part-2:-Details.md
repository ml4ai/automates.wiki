# Annotated CAST Passes Details

## Prototype for new Annotated Cast pass:

Each pass does a traversal of the annotated CAST, which means that code for the visitor pattern is repeated on any given pass. To facilitate implementing a new pass, we have a prototype of the visitor code that can be used as a starting point for a new pass. This prototype can be found at 
**TODO:** Edit link once merged
[`automates/program_analysis/CAST2GrFN/visitors/ann_cast_prototype.py`](https://github.com/ml4ai/automates/blob/jobagy/annotated-cast/automates/program_analysis/CAST2GrFN/visitors/ann_cast_pass_prototype.py)