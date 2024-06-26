# The Datatype
A C-like programm will be tokenized and then put into an individually built java-class tree.
For that we have our own NodeType with the following attributes.
Depending on the type of Node we need to display, different attributes will be filled with the corresponding data.
Down below you will find a list, where the already implemented NodeTypes store their data.

# Node Types AST
## Possible Fields
* **type (NodeTypeEnum)** -> _always contains the type of the node_
* **body (List<Nodes>)** -> _for nodes that contain blocks of code_
* **value (String)** -> _names of variables and function calls_
* **left (Node)** -> _variable use -> look up below_
* **right (Node)** -> _variable use -> look up below_
* **operator (String)** -> _for binEpx and assignments (sometimes type info)_
* **condition (Node)** -> _variable use -> look up below_
* **alternative (List<Nodes>)** -> _for if's the else (for functions paramater infos)_

## NodeType filled fields 
### ProgramNode
* body -> a list of all the nodes from the file (last node will be Terminator)

### IfStatement
* condition -> binExp for entry
* body -> statements inside {...}
* alternative -> else nodes (in case of else if -> multiple)

### ElseStatement
* condition -> if its an else if block
* body -> statements inside {...}

### BinaryExpression
* left -> left part of expression
* operator -> for that level
* right -> right part of expression

### WhileStatement
* left -> loop variable (ie. int i = 0)
* condition -> for exiting loop (ie. i > 5)
* right -> increment (ie. i++)
* body -> body of loop
(in while-loops only condition is set!)

### Declaration
* value -> name of variable
* condition -> for inits like int x = 5;

### FunctionCall
* value -> name of function
* alternative -> list of call-parameters

### FunctionDeclaration
* operator -> return type
* value -> function name
* alternative -> parameters (as literal nodes with type in operator and value in type)
* body -> all statements inside {...}

### Return
* condition -> for cases like "return add(3,4)-3;"

### More
* imports will simply paste the code from the imported file at the beginning (only works with local files in our format)
* define will be handled as normal variables
* += and ++ will be transformed into binary expressions
* !(not-operator) will be a binary Expression with "!" as operator and the value/condition in right (in case of nesting ! will be the main operator and the rest in the left node)
