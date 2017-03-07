The Meta-Generator language is a user friendly template language for generating program code or any other output. The MetaDslx framework translates the Meta-Generator description to a C# class. When the generator is used, actually this C# class is executed. This C# class performs all the operations defined in the generator. A generator can traverse any C# (or .NET) object graph passed to it, including an instance of a meta-model. 

The main advantage of the Meta-Generator language is that it is much more readable and allows much more control over formatting the output than other template languages.

The following pages provide detailed documentation of the Meta-Generator language:
* [[Templates|Meta-Generator-Templates]]: describes how templates can be defined
* [[Functions|Meta-Generator-Functions]]: describes how functions can be defined
* [[Formatting|Meta-Generator-Formatting]]: describes how the generator supports formatting the output
* [[Statements|Meta-Generator-Statements]]: describes the control statements of the generator
* [[Configuration|Meta-Generator-Configuration]]: describes how the generator can be customized using properties and external functions
