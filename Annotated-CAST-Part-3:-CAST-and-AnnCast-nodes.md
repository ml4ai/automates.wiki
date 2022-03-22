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
**Todo**