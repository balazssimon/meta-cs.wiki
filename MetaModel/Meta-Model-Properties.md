This part describes how you can define properties in the Meta-Model language. Two properties can be in an association, which means that if one of the properties is set, the other end of the association is also set automatically. Properties can have single values or they can be collections. Properties can override other properties with more specific types. Properties can be subsets of other properties, which means that if a value is added to a subset, the value is also added to the superset automatically.

#Single valued properties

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

Associations bind two properties together such that if one end of the association is set, the other end is automatically set by the MetaDslx framework.

#Collection properties


#Property redefinition


#Property subsetting
