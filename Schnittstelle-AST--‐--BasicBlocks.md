# The Datatype
A C-like programm will be tokenized and then put into an individually built java-class tree.
For that we have our own NodeType with the following attributes.
Depending on the type of Node we need to display, different attributes will be filled with the corresponding data.
Down below you will find a list, where the already implemented NodeTypes store their data.

# Node Types AST
## Possible Fields:
* **type (NodeTypeEnum)** -> _always contains the type of the node_
* **body (List<Nodes>)** -> _for nodes that contain blocks of code_
* **value (String)** -> _names of variables and function calls_
* **left (Node)** -> _variable use -> look up below_
* **right (Node)** -> _variable use -> look up below_
* **operator (String)** -> _for binEpx and assignments_
* **condition (Node)** -> _variable use -> look up below_
* **alternative (List<Nodes>)** -> _variable use -> look up below_

## NodeType filled fields 
### IfStatement
* condition -> binExp for entry
* body -> statements inside {...}
* alternative -> else block

### BinaryExpression
* left -> left part of expression
* operator -> for that level
* right -> right part of expression

### WhileStatement
* left -> loop variable (ie. int i = 0)
* condition -> for exiting loop (ie. i > 5)
* right -> increment (ie. i++)
* body -> body of loop
(in while only condition is set!)

### Declaration
* value -> name of variable
* condition -> for inits like int x = 5;

### Function call
* value -> name of function
* alternative -> list of call-parameters

### Return
* condition -> for cases like "return add(3,4)-3;"
