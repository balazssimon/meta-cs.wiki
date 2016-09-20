The Meta-Model language provides a compact and human readable way of describing meta-models. The MetaDslx framework generates C# classes from this Meta-Model description. These C# classes form the basis of the implementation of the meta-model. The implementation consists of thread-safe immutable classes and also thread-safe builder classes.

A meta-model consists of namespaces, classes and associations:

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

Namespaces have the same syntax and meaning as in C#.

Classes can have properties and operations. They support inheritance, even multiple inheritance.

Associations bind two properties together such that if one end of the association is set, the other end is automatically set by the MetaDslx framework.

From the Meta-Model code above the following C# public API is generated for the meta-model:

```csharp
namespace Sample.Namespace
{
    public interface Person
    {
        string Name { get; }
    }

    public interface PersonBuilder
    {
        string Name { get; set; }
        Func<string> NameLazy { get; set; }
    }


    public interface Husband : Person
    {
        Wife Wife { get; }

        HusbandBuilder ToMutable();
        HusbandBuilder ToMutable(MetaDslx.Core.MutableModel model);
    }

    public interface HusbandBuilder : PersonBuilder
    {
        WifeBuilder Wife { get; set; }
        Func<WifeBuilder> WifeLazy { get; set; }

        Husband ToImmutable();
        Husband ToImmutable(MetaDslx.Core.ImmutableModel model);
    }


    public interface Wife : Person
    {
        Husband Husband { get; }

        WifeBuilder ToMutable();
        WifeBuilder ToMutable(MetaDslx.Core.MutableModel model);
    }

    public interface WifeBuilder : PersonBuilder
    {
        HusbandBuilder Husband { get; set; }
        Func<HusbandBuilder> HusbandLazy { get; set; }

        Wife ToImmutable();
        Wife ToImmutable(MetaDslx.Core.ImmutableModel model);
    }


    public class MyLanguageFactory
    {
        public MyLanguageFactory(MetaDslx.Core.MutableModel model) { /* ... */ }
        public HusbandBuilder Husband() { /* ... */ }
        public WifeBuilder Wife() { /* ... */ }
    }

    public class MyLanguageInstance
    {
        public static readonly MetaDslx.Core.MetaModel MetaModel;
        public static readonly MetaDslx.Core.ImmutableModel Model;

        public static readonly MetaDslx.Core.MetaClass Husband;
        public static readonly MetaDslx.Core.MetaClass Wife;
        public static readonly MetaDslx.Core.MetaProperty Person_Name;
        public static readonly MetaDslx.Core.MetaProperty Husband_Wife;
        public static readonly MetaDslx.Core.MetaProperty Wife_Husband;
    }

    public static class MyLanguageDescriptor
    {
        public const string Uri = "http://example.org/mylang/1.0";
        public static class Person
        {
            public static readonly MetaDslx.Core.ModelProperty NameProperty;
        }
        public static class Husband
        {
            public static readonly MetaDslx.Core.ModelProperty WifeProperty;
        }
        public static class Wife
        {
            public static readonly MetaDslx.Core.ModelProperty HusbandProperty;
        }
    }
}
```
