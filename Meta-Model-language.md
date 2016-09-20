The Meta-Model language provides a compact and human readable way of describing meta-models. The MetaDslx framework generates C# classes from this Meta-Model description. These C# classes form the basis of the implementation of the meta-model. The implementation consists of thread-safe immutable classes and also thread-safe builder classes.

A meta-model consists of namespaces, classes and associations:

```csharp
namespace Sample.Namespace
{
    metamodel MyLanguage;

    class Person
    {
        string Name;
    }

    class Husband : Person
    {
        Wife Wife;
    }

    class Wife : Person
    {
        Husband Husband;
    }

    association Husband.Wife with Wife.Husband;
}
```