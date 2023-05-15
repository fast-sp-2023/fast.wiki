FAST shares the same graph format with its predecessors including ODGen, which extends the original Joern's PHP CPG format and has loose compatibility with that format. 

| Node Type Name | Description |
| -------------- | ----------- |
| AST | AST nodes |
| Artificial | `ENTRY` and `EXIT` nodes |
| Artificial_AST | Dummy functions and other dummy AST nodes |
| Name | Name nodes |
| Object | Object nodes |


| Edge Type Name | Description |
| -------------- | ----------- |
| PARENT_OF | AST edges (parent to children)  |
| FLOWS_TO | Control flow edges  |
| CALLS | Call edges  |
| POSSIBLY_CALLS | Unresolved call edges |
| REACHES | Data flow edges (created by traditional approaches)  |
| OBJ_REACHES | Data flow edges (created by object def-use)  |
| CONTRIBUTES_TO | Object-level data flow edges  |
| NAME_TO_OBJ | Name-to-object edges |
| OBJ_TO_PROP | Object-to-property edges |
| REFERS_TO | Look-up edges (AST nodes to object nodes)  |
