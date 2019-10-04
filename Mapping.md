# Mapping Collections
## Common Usage
You need to create a class inheriting from **CollectionMapperRavenDB** class. <br>
Use the **Map** method to map the class between angle brackets to a particular collection:

```csharp
public class MyMapper : CollectionMapperRavenDB
{
    public MyMapper()
    {
        Map<Account>("MyUniqueAccounts");
        Map<Bank>("SuperSpecialBanks");
        Map<User>("xUsersx");
        ...
        ...
    }
}
```

## Multiples classes to the same Collection
```csharp
public class FruitsMapper : CollectionMapperRavenDB
{
    public FruitsMapper()
    {
        Map<Apple>("Fruits");
        Map<Banana>("Fruits");
        Map<Strawberry>("Fruits");
    }
}
```
### Or
```csharp
public class FruitsMapper : CollectionMapperRavenDB
{
    public FruitsMapper()
    {
        Map("Fruits", typeof(Apple), typeof(Banana), typeof(Strawberry));
    }
}
```

## Merge Mappers
You can create multiples mappers and merge them:

```csharp
public class MyMapper : CollectionMapperRavenDB
{
    public MyMapper(FruitsMapper fruitsMapper)
    {
        Map<Account>("Accounts");
        Map<Bank>("Banks");
        Map<User>("Users");
        
        Merge(fruitsMapper);
    }
}
```
>In the above example, all mappings of class **FuitsMapper** come into **MyMapper**

## Using public methods
The methods **Map** and **Merge** are publics. These methods can be accessed outside the class:
```csharp
public class MyMapper : CollectionMapperRavenDB
{
    public MyMapper() { }
}

public class AnotherMapper : CollectionMapperRavenDB
{
    public AnotherMapper() { }
}


public class Main
{
    MyMapper myMapper = new MyMapper();
    AnotherMapper anotherMapper = new AnotherMapper();

    public Main()
    {
        myMapper
          .Map("FantasticFruits", typeof(Apple), typeof(Banana))
          .Map<Strawberry>("CommonFruits");

       anotherMapper
          .Map<Car>("Vehicles")
          .Map<Tractor>("Vehicles")
          .Map<Motorcycle>("Vehicles")
          .Merge(myMapper);
    }
}
```