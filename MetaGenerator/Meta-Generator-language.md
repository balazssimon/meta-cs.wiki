The Meta-Generator language is a user friendly template language for generating program code or any other output. The MetaDslx framework translates the Meta-Generator description to a C# class. When the generator is used, actually this C# class is executed. This C# class performs all the operations defined in the generator. A generator can traverse any C# (or .NET) object graph passed to it, including an instance of a meta-model. 

The main advantage of the Meta-Generator language is that it is much more readable and allows much more control over formatting the output than other template languages.

## Adding a new generator to a C# project

A new generator can be added to any C# project by right clicking the project and selecting **Add > New Item...** and choosing the "Meta Generator" project item in the **Visual C# Items** collection. A generator has no dependencies, it will be transcribed to a standalone C# class.

Note that the C# code translated from the Meta Generator description contains comments with numbers. These numbers indicate the line and column number of the Meta Generator description from which the C# code was translated. This is necessary because the Meta Generator description is not compiled, but only transscribed to C#, and hence, compilation errors will appear in the C# code not in the generator code. These comments allow you to find the location of the original code in the Meta Generator description easier, so that it can be corrected if necessary.

## Overview of the features of the Meta-Generator language

The following pages provide detailed documentation of the Meta-Generator language:
* [[Templates|Meta-Generator-Templates]]: describes how templates can be defined
* [[Functions|Meta-Generator-Functions]]: describes how functions can be defined
* [[Formatting|Meta-Generator-Formatting]]: describes how the generator supports formatting the output
* [[Statements|Meta-Generator-Statements]]: describes the control statements of the generator
* [[Configuration|Meta-Generator-Configuration]]: describes how the generator can be customized using properties and external functions

