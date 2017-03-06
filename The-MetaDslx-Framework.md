# MetaDslx languages for defining DSLs

The MetaDslx framework provides three custom languages for creating your own Domain Specific Languages (DSLs):
* [[Meta-Model language|Meta-Model-language]] (*.mm)
* [[Meta-Generator language|Meta-Generator-language]] (*.mgen)
* [[Meta-Compiler language|Meta-Compiler-language]] (*.ag4)

The Meta-Model language provides a compact and human readable way of describing meta-models. The MetaDslx framework generates C# classes from this Meta-Model description. These C# classes form the basis of the implementation of the meta-model. The implementation consists of thread-safe immutable classes and also thread-safe builder classes.

The Meta-Generator language is a user friendly template language for generating program code or any other output. The MetaDslx framework translates the Meta-Generator description to a C# class. When the generator is used, actually this C# class is executed. This C# class performs all the operations defined in the generator. A generator can traverse any C# (or .NET) object graph passed to it, including an instance of a meta-model. 

The Meta-Compiler language is an extended ANTLR4 grammar. ANTLR4 is extended with annotations which can capture semantic information. You can define your own programming language using these grammars. Based on these grammar descriptions the MetaDslx framework generates a Roslyn-style immutable compiler for your language. The generated compiler uses the fast and powerful ANTLR4 for parsing, it provides automatic semantic analysis based on the semantic annotations, and it builds an instance of a meta-model automatically.

Combining the Meta-Model, the Meta-Compiler and the Meta-Generator languages you can build powerful DSLs based on thread-safe and lock-free immutable object graphs.


# Architecture of the MetaDslx framework

The MetaDslx framework consists of the following modules:
* MetaDslx.Core
* MetaDslx.Compiler.Antlr4

The MetaDslx.Core module is the minimal runtime for running applications built with the MetaDslx framework. This module contains the essential classes for Meta-Models and Meta-Generators.

The MetaDslx.Compiler.Antlr4 module contains the runtime for running Meta-Compilers. This module is separated from MetaDslx.Core because the compilers have dependencies on ANTLR4, hence, if Meta-Compilers are not used for a DSL, the unnecessary dependencies do not have to be referenced.
