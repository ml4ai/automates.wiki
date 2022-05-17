# Annotated CAST Passes Details

## Prototype for new Annotated Cast pass:

Each pass does a traversal of the annotated CAST, which means that code for the visitor pattern is repeated on any given pass. To facilitate implementing a new pass, we have a prototype of the visitor code that can be used as a starting point for a new pass. This prototype can be found at [`automates/program_analysis/CAST2GrFN/visitors/ann_cast_prototype.py`](https://github.com/ml4ai/automates/blob/jobagy/annotated-cast/automates/program_analysis/CAST2GrFN/visitors/ann_cast_pass_prototype.py)

## `IdCollapsePass`
Three main purposes:
1. Collapsing ids of `AnnCastName` nodes stating with zero.  This is mainly necessary for CAST generated on the GCC side, since GCC assigns random ids (read as multiple digit ids) to identifiers.
2. Determining `AnnCastName` nodes are global variables.  We say that something is global if it is used at the module scope.  If a name node is used at the module scope, we add it to `PipelineState`'s `module_node.used_vars` dict.  This dict is used by `PipelineState`'s methods `is_global_var()` and `all_globals_dict()`.
3. Determining if a `AnnCastCall` node has an associated `AnnCastFunctionDef`, and determining the `invocation_index` of the Call node.  

## `ContainerScopePass` 
Four main purposes:
1. Store the container scope for each `AnnCastName` node.
2. Keep track of accessed variables (read from), modified variables  (assigned to), and used variables (accessed or modified) for each container.  This included propagating up accessed, modified, and used variables to enclosing container scopes.  For locals, the propagation stops at the closest function container scope, but for globals it continues until the module scope.  
3.  Determine if an `AnnCastCall` node should be a GrFN 2.2 type Call, and if so, make a deep copy of its associated `AnnCastFunctionDef`.
4.  Create `GrfnContainerSrcRef` for each container.  This is used to populate GrFN container metadata.

### `VariableVersionPass`
Three main purposes:
1. Determine container scope dependent versions for each `AnnCastName` node, and create GrFN `VariableNode`s for modified variables.
2. Populate container top and bottom interfaces.  For If and Loop containers, used variables are propagated through the top interface, and modified variables are propagated through the bottom interface.  For Calls and FunctionDefs arguments/parameters and used globals are propagated through the top interface, while modified globals and return value (if existent) is propagated through the bottom interface.
3. For CAST coming from Python, dummy assignments are added at the top of functions so that variable propagation is in line with CAST coming from GCC.

### `GrfnVarCreationPass`
