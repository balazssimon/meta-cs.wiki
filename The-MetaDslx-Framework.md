The MetaDslx framework provides three custom languages for creating your own Domain Specific Languages (DSLs):
* [[Meta-Model language|Meta-Model-language]] (*.mm)
* [[Meta-Generator language|Meta-Generator-language]] (*.mgen)
* [[Meta-Compiler language|Meta-Compiler-language]] (*.ag4)

The Meta-Model language provides a compact and human readable way of describing meta-models. The MetaDslx framework generates C# classes from this Meta-Model description. These C# classes form the basis of the implementation of the meta-model. The implementation consists of thread-safe immutable classes and also thread-safe builder classes.

The Meta-Generator language is a user friendly template language for generating program code. The MetaDslx framework generates a C# class from this Meta-Generator description. This C# class can perform all the operations defined in the generator. A generator can traverse any C# object graph passed to it, including an instance of a meta-model. 

The Meta-Compiler language is an extended ANTLR4 grammar. ANTLR4 is extended with annotations which can capture semantic information. You can define your own programming language using these grammars. Based on these grammar descriptions the MetaDslx framework generates a Roslyn-style immutable compiler for your language. The generated compiler uses the fast and powerful ANTLR4 for parsing, it provides automatic semantic analysis based on the semantic annotations, and it builds an instance of a meta-model automatically.

Combining the Meta-Model, the Meta-Compiler and the Meta-Generator languages you can build powerful DSLs based on thread-safe and lock-free immutable object graphs.
