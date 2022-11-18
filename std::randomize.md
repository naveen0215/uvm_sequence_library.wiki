std::randomize() is also called as Scope-Randomize Function. Scope randomize gives you the ability to randomize variables that are not members of a Class and even multiple variables can be randomized at the same time with either of the methods shown below. This scope randomize is generally done for the local variables which are declared without the rand function and also users can specify random constraints for it. Even it can accept the inline constraints using the “with” clause. Below there are some syntaxes for declaring std::randomize function.    

* **Syntax:**   
```
std::randomize (variable);
std::randomize (variable) with { constraint's; };

std::randomize (variable-1, variable-2 ... variable-n);
std::randomize (variable-1, variable-2 ... variable-n) with { constraint's; };
```  

* **Example:**   











 You can use std lib's std::randomize() to randomize a class member variable, but if you try to use Class's randomize() call to randomize a function or task scope variable, as shown in example 1.2, you'll get the following type of compilation error.


