A Meta Generator file consists of the following sections in the following order:
* namespace declaration
* generator declaration
* using declarations
* properties declaration
* external functions
* generator templates and functions

## namespace and generator declaration

The namespace declaration defines the C# namespace, the generator declaration defines the C# name of the class translated from the Meta Generator code. The generator declaration also defines the root of the object graph which can be traversed by the generator to produce output.

For example:
```
namespace MGenTutorial;
generator HelloGenerator for IEnumerable<Person>;

template ListNames()
	[loop(p:Instances; separator sep = ", ")]
[p.Name][sep]\
	[end loop]
end template
```

From these the following C# code will be translated:
```csharp
namespace MGenTutorial //1:1
{
    public class HelloGenerator //2:1
    {
        private IEnumerable<Person> Instances; //2:1

        public HelloGenerator() //2:1
        {
        }

        public HelloGenerator(IEnumerable<Person> instances) : this() //2:1
        {
            this.Instances = instances;
        }
		
		public string ListNames() //4:1
		{
		    // ...
		}
	}
}
```

The *Instances* property can be used to access the root of the object graph from templates and functions. The root can be of any type, but it is usually a collection of some values.

The root object(s) can be specified as a parameter of the constructor. The generator can be used from C# like this:
```csharp
namespace MGenTutorial
{
    public class Person
    {
        public string Name { get; set; }
    }

    class Program
    {
        static void Main(string[] args)
        {
            List<Person> persons = new List<Person>();
            persons.Add(new Person() { Name = "Alice" });
            persons.Add(new Person() { Name = "Bob" });
            HelloGenerator generator = new HelloGenerator(persons);
            Console.WriteLine(generator.ListNames());
        }
    }
}
```

This will print the following to the standard output:
```
Alice, Bob
```

Note that the C# code translated from the Meta Generator description contains comments with numbers. These numbers indicate the line and column number of the Meta Generator description from which the C# code was translated. This is necessary because the Meta Generator description is not compiled, but only transscribed to C#, and hence, compilation errors will appear in the C# code not in the generator code. These comments allow you to find the location of the original code in the Meta Generator description easier, so that it can be corrected if necessary.

When a generator is written for a DSL defined by the Meta-Model language, the root object type is usually *IEnumerable\<ISymbol\>*, i.e. the list of all the symbols in a model.

## using declarations

Using declarations can be used to import .NET namespaces into the generator and also to import templates and functions from other generators. This way we can split a generator into multiple units.

The *using* declarations have the following syntax:
```
using MetaDslx.Languages.Meta;
using generator OtherGenerator;
```

The *using generator* declaration imports another generator into this generator. Then the templates and functions of the imported generator can also be accessed:
```
template UsingTheOtherGenerator()
	[OtherGenerator.SomeTemplate("hello")]
	[OtherGenerator.SomeFunction(Instances)]
end template
```

The imported generator does not know the *Instances* property of the importing generator, so the appropriate objects must be passed to the templates and functions of the imported generator.

## properties declaration

A generator usually needs some properties for configuration (e.g. whether to generate something or not, how to format the output, etc.). These properties can be defined in the *properties* declaration. The properties can also have default values. The *properties* declaration is hierarchical, so the various configuration options can be grouped. Imported generators do not know about the properties of the importing generator, hence, the imported generators have to be configured separately, if needed.

An example for a generator with a *properties* declaration:
```
namespace MGenTutorial;
generator HelloGenerator for IEnumerable<Person>;

properties Properties
	bool GenerateXsd = true;
	string DefaultNamespace = "";
	properties XsdOptions
		bool GenerateElements = false;
	end properties
end properties

template GenerateCSharp()
namespace [Properties.DefaultNamespace]
{
}
end template
```

The name of the property groups have to be specified after the **properties** keyword. Properties are like conventional variable declarations.

A generator with the above configuration section can be used from C# as:
```csharp
class Program
{
    static void Main(string[] args)
    {
        HelloGenerator generator = new HelloGenerator();
        generator.Properties.DefaultNamespace = "MGenTutorial";
        generator.Properties.XsdOptions.GenerateElements = true;
        Console.WriteLine(generator.GenerateCSharp());
    }
}
```

## external functions

A generator can define external functions. These functions are implemented in C#, which is a bit more convenient than the generator's function syntax, however, the generator can still call them. In addition, these external functions can be used as extension methods inside the generator code, so they make the use of these functions nicer. Of course, extension methods can be defined in normal C# code as well, and they can be used inside the generator like any other .NET function, but external functions defined in the generator makes it possible to port the Meta Generator language to Java or other programming languages which have no extension method support at all.

An external function has no body, only a header:
```
extern function string ToCamelCase(string identifier)
extern function string ToPascalCase(string identifier)
```

If a generator defines any external functions, the translated C# code will contain an interface called *I[GeneratorName]Extensions*. This interface has to be implemented in a C# class called *[GeneratorName]Extensions*, and the generator will call this class when it sees a call to an external function.

For example, if the generator contains the two external functions, the following interface will appear in the translated C# code:
```csharp
internal interface IHelloGeneratorExtensions
{
	string ToCamelCase(string identifier); //12:8
	string ToPascalCase(string identifier); //13:8
}
```

And it has to be implemented in a separate C# class (HelloGeneratorExtensions.cs):
```
namespace MGenTutorial
{
    class HelloGeneratorExtensions : IHelloGeneratorExtensions
    {
        public string ToCamelCase(string identifier)
        {
            if (string.IsNullOrEmpty(identifier)) return identifier;
            else return identifier[0].ToString().ToLower() + identifier.Substring(1);
        }

        public string ToPascalCase(string identifier)
        {
            if (string.IsNullOrEmpty(identifier)) return identifier;
            else return identifier[0].ToString().ToUpper() + identifier.Substring(1);
        }
    }
}
```

Now these functions can be used in the generator either as conventional functions or as extension methods:
```
template ListNamesCamelCase()
	[loop(p:Instances; separator sep = ", ")]
[ToCamelCase(p.Name)][sep]\
	[end loop]
end template

template ListNamesPascalCase()
	[loop(p:Instances; separator sep = ", ")]
[p.Name.ToPascalCase()][sep]\
	[end loop]
end template
```

## templates and functions

The rest of the generator code contains [[templates|Meta-Generator-Templates]] and [[functions|Meta-Generator-Functions]].
