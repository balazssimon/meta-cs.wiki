This is an overview about the untyped access of the objects of a meta-model.

## The Meta-Model code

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

## The generated C# untyped implementation

In addition to the C# typed API described in the [[overview|Meta-Model-Overview]], the following untyped API is also generated from the Meta-Model code:

```csharp
namespace Sample.Namespace
{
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

The 'MyLanguageInstance' represents an instance of your meta-model. It can be used when you would like to reference your meta-model from other meta-models, or when you need type information at runtime about your model objects. You can access the whole Meta-Model which you specified in the Meta-Model code above through [Language]Instance.MetaModel.

The 'MyLanguageDescriptor' contains the URI of the meta-model (used in XML-serialization), and also the property descriptors of all the properties of all the classes in the meta-model. These properties can be used to access and manipulate objects in an untyped manner.


## The untyped factory

The generated 'MyLanguageFactory' is a descendant of the following class:
```csharp
public abstract class ModelFactory
{
	public abstract MutableModel Model { get; }
	public abstract MutableSymbol Create(Type type);
	public abstract MutableSymbol Create(string type);
}
```

Through the 'Model' property you can access the mutable model for which the factory was created. The 'Create()' methods are for creating new objects in an untyped way:
```csharp
MetaDslx.Core.MutableModel model = new MetaDslx.Core.MutableModel();
MyLanguageFactory factory = new MyLanguageFactory(model);
MutableSymbol husband = factory.Create('Husband');
MutableSymbol wife = factory.Create(typeof(Wife));
```


## Untyped objects

All (mutable and immutable) objects implement the following interface:
```csharp
public interface IMetaSymbol
{
    ModelSymbolInfo MSymbolInfo { get; }
    Type MSymbolImmutableType { get; }
    Type MSymbolMutableType { get; }
    MetaModel MMetaModel { get; }
    MetaClass MMetaClass { get; }
    SymbolId MId { get; }

    string MName { get; }
    bool MIsScope { get; }
    bool MIsType { get; }

    IMetaSymbol MParent { get; }
    IReadOnlyList<IMetaSymbol> MChildren { get; }
}
```


## Untyped immutable objects

All immutable objects implement the following interface:
```csharp
public interface ImmutableSymbol : IMetaSymbol
{
    ImmutableModel MModel { get; }
    new ImmutableSymbol MParent { get; }
    new ImmutableModelList<ImmutableSymbol> MChildren { get; }

    ImmutableList<ModelProperty> MProperties { get; }
    ImmutableList<ModelProperty> MAllProperties { get; }
    ModelProperty MGetProperty(string name);
    ImmutableList<ModelProperty> MGetProperties(string name);

    ImmutableSymbol MType { get; }

    object MGet(ModelProperty property);
    bool MHasConcreteValue(ModelProperty property);
    bool MIsSet(ModelProperty property);

    MutableSymbol ToMutable();
    MutableSymbol ToMutable(MutableModel mutableModel);
}
```

## Untyped mutable objects

All mutable objects implement the following interface:
```csharp
public interface MutableSymbol : IMetaSymbol
{
    bool MIsReadOnly { get; }
    MutableModel MModel { get; }
    new MutableSymbol MParent { get; }
    new ImmutableModelList<MutableSymbol> MChildren { get; }

    ImmutableList<ModelProperty> MProperties { get; }
    ImmutableList<ModelProperty> MAllProperties { get; }
    ModelProperty MGetProperty(string name);
    ImmutableList<ModelProperty> MGetProperties(string name);
    void MAttachProperty(ModelProperty property);

    new string MName { get; set; }
    MutableSymbol MType { get; set; }

    object MGet(ModelProperty property);
    bool MHasConcreteValue(ModelProperty property);
    bool MIsSet(ModelProperty property);
    void MSet(ModelProperty property, object value);
    void MSetLazy(ModelProperty property, Func<object> value);
    void MAdd(ModelProperty property, object value);
    void MAddLazy(ModelProperty property, Func<object> value);
    void MMakeCreated();

    ImmutableSymbol ToImmutable();
    ImmutableSymbol ToImmutable(ImmutableModel immutableModel);
}
```



