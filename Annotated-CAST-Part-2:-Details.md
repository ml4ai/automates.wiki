# Annotated CAST Passes Details

## Prototype for new Annotated Cast pass:

Each pass does a traversal of the annotated CAST, which means that code for the visitor pattern is repeated on any given pass. To facilitate implementing a new pass, we have a prototype of the visitor code that can be used as a starting point for a new pass. This prototype can be found at [`automates/program_analysis/CAST2GrFN/visitors/ann_cast_prototype.py`](https://github.com/ml4ai/automates/blob/jobagy/annotated-cast/automates/program_analysis/CAST2GrFN/visitors/ann_cast_pass_prototype.py)

## `IdCollapsePass`
The `IdCollapsePass` has three main purposes
1. Collapsing ids of `AnnCastName` nodes stating with zero.  This is mainly necessary for CAST generated on the GCC side, since GCC assigns random ids (read as multiple digit ids) to identifiers.
2. Determining `AnnCastName` nodes are global variables.  We say that something is global if it is used at the module scope.  If a name node is used at the module scope, we add it to `PipelineState`'s `module_node.used_vars` dict.  This dict is used by `PipelineState`'s methods `is_global_var()` and `all_globals_dict()`.
3. Determining if a `AnnCastCall` node has an associated `AnnCastFunctionDef`, and determining the `invocation_index` of the Call node.  