This document summarizes the attributes of CAST and Annotated CAST nodes. CAST node classes are automatically generated from the Swagger spec, and include many Swagger internal attributes/methods that are not used in the PA pipeline.  This document only lists attributes which are used in the PA pipeline, and for some, we give hints on how they are used.

# CAST Nodes
    AstNode:
      - Base class
    Assignment:
      - left: AstNode
      - right: AstNode
    Attribute:
      - value: AstNode
      - attr: Name 
    BinaryOp:
      - left: AstNode
      - right: AstNode
      - op: BinaryOperator
    BinaryOperator: Enum of operators
    Boolean:
      - boolean: bool
    Call: 
      - func: Name
      - arguments: List[AstNode]  (often Var or literal, but could be expression for example)
    ClassDef:
      - name: str
      - funcs: List[FunctionDef]
      - fields: List[Var]
      - bases: List[str]
    Dict:
      - keys: List[AstNode]
      - values: List[AstNode]
    Expr:
      - expr: AstNode
    FunctionDef:
      - name: str (TODO: convert this to a Name node (currently in Py2CAST, also do for GCC2CAST))
      - func_args: List[Var]
      - body: List[AstNode]
    List:
      - values: List[AstNode]
    Loop:
      - expr: AstNode
      - body: List[AstNode]
    ModelBreak: basically unused, and no fields
    ModelContinue: basically unused, and no fields
    ModelIf:
      - expr: AstNode
      - body: List[AstNode] (if body)
      - orelse: List[AstNode] (else body)
    ModelReturn:
      - value: AstNode
    Module:
      - name: str
      - body: List[AstNode]
    Name:
      - name: str
      - id: integer
    Number:
      - number: float (any number in python)
    Set:
      - values: List[AstNode]
    String:
      - string: str
    SourceRef: (We do not have an AnnCastSourceRef, we just use SourceRef)
      - source_file_name: str
      - col_start: number
      - col_end: number
      - row_start: number
      - row_end: number
    Subscript:
      - value: AstNode
      - slice: AstNode
    Tuple:
      - values: List[AstNode]
    UnaryOp:
      - value: AstNode
      - op: UnaryOperator 
    UnaryOperator: Enum of operators
    VarType: Enum, but its empty and unused
    Var:
      - val: Name
      - type: VarType (unused)


All of the above nodes `X` are converted to Annotated Cast nodes with names `AnnCastX` except the following:
  - `SourceRef`: the Annotated Cast node copies the `SourceRef` from the associated CAST node
  - `BinaryOperator`, `UnaryOperator`, `VarType`: these are simply enums


# Annotated CAST nodes
For every CAST node `NodeName` there is an associatd Annotated CAST node called `AnnCastNodeName`, with the exception of `AnnCastNode`.  `AnnCastNode` is the Annotated CAST analog of `AstNode`.  Each Annotated CAST node has the same attributes as it associated CAST node, excluding the Swagger generated internal attributes.  Many Annotated CAST nodes have additional attributes which are populated during the various Annotated CAST passes.  Below, we list the attributes we have added to Annotated CAST nodes.
j    
    AnnCastCall: 
    added attributes to store information for GrFN interfaces
    **TODO:** update if any removed
      # dicts mapping a Name id to its fullid
      - top_interface_in: Dict[var_id, fullid]
      - top_interface_out: Dict[var_id, fullid]
      - bot_interface_in: Dict[var_id, fullid]
      - bot_interface_out: Dict[var_id, fullid]

    AnnCastFunctionDef: 
    added attributes include:
      - information on modified, accessed, and used variables
      - information for GrFN interfaces
      - information on variable versions
    
      # for bot_interface_in
      - ret_val: 
      - modified_globals: 
      - modified_vars: Dict[var_var_id, var_name]
      - accessed_vars: Dict[var_var_id, var_name]
      - used_vars: Dict[var_id, str]
      - con_scope: List
    
    **TODO:** update if any removed
      # dicts mapping a Name id to its fullid
      - top_interface_in: Dict[var_id, fullid]
      - top_interface_out: Dict[var_id, fullid]
      - bot_interface_in: Dict[var_id, fullid]
      - bot_interface_out: Dict[var_id, fullid]
    
      # dict mapping Name id to highest version at end of "block"
      - body_highest_var_vers = Dict[var_id, version]
    
    AnnCastLoop(AnnCastNode):
    added attributes include:
      - information on modified, accessed, and used variables
      - information for GrFN interfaces
      - information on variable versions
      # dicts mapping a Name id to its string name
      - modified_vars: Dict[var_var_id, var_name]
      - accessed_vars: Dict[var_var_id, var_name]
      - used_vars: Dict[var_id, str]
      - con_scope: List
    
      # dicts mapping Name id to highest version at end of "block"
      - expr_highest_var_vers: Dict[var_id, version]
      - body_highest_var_vers: Dict[var_id, version]
    
      # dicts mapping a Name id to its fullid
      - top_interface_in: Dict[var_id, fullid]
      - top_interface_out: Dict[var_id, fullid]
      - bot_interface_in: Dict[var_id, fullid]
      - bot_interface_out: Dict[var_id, fullid]
      - condition_in: Dict[var_id, fullid]
      - condition_out: Dict[var_id, fullid]
      - decision_in: Dict[var_id, fullid]
      - decision_out: Dict[var_id, fullid]
      - exit: Dict[var_id, fullid]
    
    AnnCastModelIf:
    added attributes include:
      - information on modified, accessed, and used variables
      - information for GrFN interfaces
      - information on variable versions
      # dicts mapping a Name id to its string name
      - modified_vars: Dict[var_var_id, var_name]
      - accessed_vars: Dict[var_var_id, var_name]
      - used_vars: Dict[var_id, str]
      - con_scope: List

      # dicts mapping a Name id to variable string name
      # for variables used in the if expr
      - expr_accessed_vars: Dict[var_var_id, var_name]
      - expr_modified_vars: Dict[var_var_id, var_name]
      - expr_used_vars: Dict[var_var_id, var_name]

      # dicts mapping Name id to highest version at end of "block"
      - expr_highest_var_vers: Dict[var_id, version]
      - ifbody_highest_var_vers: Dict[var_id, version]
      - elsebody_highest_var_vers: Dict[var_id, version]
    
      # dicts mapping a Name id to its fullid
      - top_interface_in: Dict[var_id, fullid]
      - top_interface_out: Dict[var_id, fullid]
      - bot_interface_in: Dict[var_id, fullid]
      - bot_interface_out: Dict[var_id, fullid]
      - condition_in: Dict[var_id, fullid]
      - condition_out: Dict[var_id, fullid]
      - decision_in: Dict[var_id, fullid]
      - decision_out: Dict[var_id, fullid]
    
    AnnCastName:
    added attributes to store container scope for this node, its version, and its associated GrFN variable id
      # container_scope is used to aid GrFN generation
      self.con_scope = None
      # versions are bound to the cope of the variable
      self.version = None
      self.grfn_id = None