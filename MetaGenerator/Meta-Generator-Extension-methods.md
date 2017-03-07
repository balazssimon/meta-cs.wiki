Functions can also be defined in the Meta-Generator language. Functions and templates can call each other, too.

The signature of a function is the same as in C#, but it must follow the *function* keyword. The function must be ended with *end function*. The body of the function contains control statements specific to the Meta-Generator language, but the syntax of expressions are the same as in C#.

For example:
```
function void Main()
    Console.WriteLine(MainTemplate());
end function

template T1(string a)
template [a]
end template

function string F1(string a)
    return "function "+a;
end function

template MainTemplate()
    This code shows how to call functions and 
    templates from each other:
        [F1("F1")]
        [T1("T1")]
end template
```

We can call the Main() function of the generator from C# like this:
```csharp
namespace MGenTutorial
{
    class Program
    {
        static void Main(string[] args)
        {
            HelloGenerator generator = new HelloGenerator();
            generator.Main();
        }
    }
}
```

This will print the following to the standard output:
```
    This code shows how to call functions and
    templates from each other:
        function F1
        template T1
```

