This is a high level overview of the features of the Meta-Model language.

## The Meta-Model code

The meta-model of a DSL is described in a file with an '.mm' extension. A meta-model consists of namespaces, classes and associations:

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

Properties can have a single value, or they can be collections.

Associations bind two properties together such that if one end of the association is set, the other end is automatically set by the MetaDslx framework.

## The generated C# implementation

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
		string GetWifeName();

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
}
```

## Building a model from C# code

Based on the generated C# API, you can build an instance of your DSL model like this:
```csharp
MetaDslx.Core.MutableModel model = new MetaDslx.Core.MutableModel();
MyLanguageFactory factory = new MyLanguageFactory(model);
HusbandBuilder husband = factory.Husband();
husband.Name = "Joe";
WifeBuilder wife = factory.Wife();
wife.NameLazy = () => "Jane";
husband.Wife = wife;
// *** Note that you do not need this:
// wife.Husband = husband; 
// *** since the Wife.Husband and Husband.Wife properties are in an association
```

At first you have to create an MutableModel object and pass it to your own factory (MyLanguageFactory). Then, you can use the factory to create objects of your DSL. Note that the Builder API is just like the conventional mutable syntax, so it is more convenient to use than a fluent API.

Behind the builders there is an immutable data structure which is updated everytime you modify something through the builders.

## Conversion between mutable and immutable models

You can convert the mutable model to immutable like this:
```csharp
MetaDslx.Core.ImmutableModel imodel = model.ToImmutable();
```

You can create a mutable model from an immutable like this:
```csharp
MetaDslx.Core.MutableModel model2 = imodel.ToMutable();
```

By default, for performance reasons, this returns the original mutable model from which the immutable model was constructed, even if that mutable model has changed.

You can override this behavior by supplying a parameter to the ToMutable() method:
```csharp
// This is the default behavior: returns the original mutable model even if it has changed since the immutable model was created
MetaDslx.Core.MutableModel model3 = imodel.ToMutable(false); 

// This creates a new mutable model from the current immutable model:
MetaDslx.Core.MutableModel model4 = imodel.ToMutable(true);
```

## Conversion from mutable to immutable objects

You can convert from mutable objects to immutable objects like this:
```csharp
Husband ihusband = husband.ToImmutable();
Wife iwife = wife.ToImmutable();
// *** The following expressions are true:
// ihusband.Wife == iwife
// iwife.Husband == ihusband
```

However, the code above is correct only if the mutable model behind the mutable objects is not changing. If it is changing, you can use the following code instead:
```csharp
// *** We have created the immutable model 'imodel' above
Husband ihusband2 = husband.ToImmutable(imodel);
Wife iwife2 = wife.ToImmutable(imodel);
// *** The following expressions are true:
// ihusband2.Wife == iwife2
// iwife2.Husband == ihusband2
```

The 'imodel' parameter passed to the ToImmutable() functions ensures that the returned immutable objects are taken from the 'imodel' immutable model, hence, the returned objects are always consistent.

## Conversion from immutable to mutable objects

You can convert from immutable objects to mutable objects like this:
```csharp
HusbandBuilder husband2 = ihusband.ToMutable();
WifeBuilder wife2 = iwife.ToMutable();
// *** The following expressions are true:
// husband2.Wife == wife2
// wife2.Husband == husband2
```

The objects in the code above are the same as the original mutable objects in the original mutable model that was used to create the immutable model, even if the original mutable model and original mutable objects have been changed.

This is why the ToMutable() function of the immutable model returns the original mutable model by default. This ensures that there is only one mutable version of the model, while there can be multiple immutable snapshots of it.

This behavior can be overriden by specifying a mutable model as a parameter to the ToMutable() functions of the objects:
```csharp
HusbandBuilder husband3 = ihusband.ToMutable(model4);
WifeBuilder wife3 = iwife.ToMutable(model4);
// *** The following expressions are true:
// husband3.Wife == wife3
// wife3.Husband == husband3
```

This means, that the objects returned by the ToMutable() functions of the objects come from the 'model5' mutable model.

## Notes on mutable and immutable conversions

Both the mutable and immutable models use the same immutable data structure in the background. Hence, the builder operations can be costly, but they are lock-free and thread-safe. However, the conversion between mutable and immutable models is fast, it is O(1). Also, the conversion between mutable and immutable objects is O(1).

Note, that the properties initialized by lazy values are not evaluated when you convert from a mutable to an immutable model. Hence, if they haven't been evaluated (accessed) from the mutable model yet, they will return a default value when you access them from the immutable model. To evaluate all the lazy properties, you have to call the EvaluateLazyValues() method on the mutable model before converting it to an immutable model:
```csharp
model.EvaluateLazyValues();
MetaDslx.Core.ImmutableModel imodel2 = model.ToImmutable();
```


