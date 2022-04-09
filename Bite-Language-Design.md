This section deals with more on the documenting the internals of the language and it's current behavior.

If you are looking for how to code using Bite, see [Syntax](Syntax)

# Modules

A Module houses functions, variables, classes and code. The latter is important, as Bite executes code inside a module as it is imported.

When you compile a Bite program, you pass in the list of modules that are part of the program.  Each module may import one or more of the other modules included in the program.

In order to compile the program, the modules must be processed in the correct order.  To do this a dependency tree is generated based on the imports of each module.

```mermaid
graph TD; 
   A-->B;
   A-->C;
   B-->D;
   C-->D;
``` 