This part describes how you can define operations in the Meta-Model language. Operations can be defined in classes in the meta-model. You can specify your own implementation for these operations. Even if you use multiple inheritance in the meta-model, the MetaDslx framework ensures that always the desired implementation is called.

## Defining operations

The meta-model example from the [[overview|Meta-Model-Overview]] was the following:

```csharp
namespace Sample.Namespace
{
    metamodel MyLanguage(Uri="http://example.org/mylang/1.0"); 

    abstract class Person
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


## Implementing operations

