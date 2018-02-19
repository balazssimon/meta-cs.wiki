This part describes how you can define properties in the Meta-Model language. Two properties can be in an association, which means that if one of the properties is set, the other end of the association is also set automatically. Properties can have single values or they can be collections. Properties can override other properties with more specific types. Properties can be subsets of other properties, which means that if a value is added to a subset, the value is also added to the superset automatically.

## Associations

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

## Collection properties

Properties can be collections:

```csharp
class Person
{
	list<Pet> Pets;
}

class Pet
{
	Person Owner;
}

association Person.Pets with Pet.Owner;

class User
{
	set<Role> Roles;
}

class Role
{
	set<User> Users;
}

association User.Roles with Role.Users;
```

Associations also work with collection properties of 'list' and 'set'. Both 'list' and 'set' contain unique elements. The only difference is that the items of a 'list' are ordered and can be indexed.

To allow multiple elements in a collection, use the 'multi_list' and 'multi_set' types instead of 'list' and 'set', respectively. However, these multi-collections are not allowed in associations.

#Property redefinition

Properties can redefine other properties from the same class or from a superclass:
```csharp
class Person
{
	list<Pet> Pets;
}

class Pet
{
	Person Owner;
}

association Person.Pets with Pet.Owner;

class Student : Person
{
	list<Dog> Dogs redefines Person.Pets;
}

class Dog : Pet
{
	Student Friend redefines Pet.Owner;
}

association Student.Dogs with Dog.Friend;
```

Property redefinition is usually used for constraining the type of the redefined property to a more specific type. The kind (single valued, list, set, multi_list, multi_set) of the redefined and redefining properties must be the same. Properties which redefine each other are stored in the same memory slot. This saves memory and also ensures consistency. When a value is assigned or added to a redefined or redefining property, all the type constraints are checked at once. Thus, if the value violates at least one constraint, an exception will be thrown immediately on assignment to avoid getting errors later.

## Property subsetting

```csharp
class Person
{
	list<Pet> Pets;
}

class Pet
{
	Person Owner;
}

association Person.Pets with Pet.Owner;

class Student : Person
{
	list<Dog> Dogs subsets Person.Pets;
}

class Dog : Pet
{
	Student Friend redefines Pet.Owner;
}

association Student.Dogs with Dog.Friend;
```

Property subsetting is used for constraining the values of the subsetting property to be a subset of the subsetted property. Property subsetting can only be used with 'list' or 'set' collections. If a value is added to the subsetting property, the MetaDslx framework automatically adds the value to the subsetted property. If a value is removed from a subsetted property, the the MetaDslx framework automatically removes the value from the subsetting property.
