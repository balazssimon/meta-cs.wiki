The most important part of the Meta-Generator language is a template. Templates define what the generator outputs when it is executed.

A template is translated to a C# function which returns a string. This string represents the output result of the template. It can be written to a file or can be embedded in another template.

The following example shows how a generator is defined with a simple Hello World template (*HelloGenerator.mgen* file):
```
namespace MGenTutorial;
generator HelloGenerator for object;

template SayHello(string name)
Hello, [name]!
end template
```

A template can have parameters, like any function in C#. The syntax of the parameter list is the same as in C#.

The contents of a template goes to the output of the template. The code between square brackets is used for controlling the output. Everything outside of square brackets is printed directly to the output.

This is how the generator can be called from C#:
```csharp
namespace MGenTutorial
{
    class Program
    {
        static void Main(string[] args)
        {
            HelloGenerator generator = new HelloGenerator();
            string output = generator.SayHello("World");
            Console.WriteLine(output);
        }
    }
}
```

This program will output:
```
Hello, World!
```

The code above works, because the *HelloGenerator.mgen* generator file above is translated to a C# code called *HelloGenerator.cs* with the following content:
```csharp
namespace MGenTutorial
{
	public class HelloGenerator
	{
		public HelloGenerator()
        {
        }

        public HelloGenerator(object instances) : this()
        {
            this.Instances = instances;
        }
		
		public string SayHello(string name)
        {
			// C# code translated from the SayHello template
		}
	}
}
```



