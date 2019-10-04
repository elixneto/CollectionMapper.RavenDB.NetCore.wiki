# Mapping Collections
## Common Usage
You need to create a class inheriting from **CollectionMapperRavenDB** class:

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

## Using public methods
```csharp
public class MyMapper : CollectionMapperRavenDB
{
    public MyMapper()
    {

    }
}

public class Main
{
    MyMapper myMapper = new MyMapper();

    public Main()
    {
        myMapper
          .Map<Apple>("FantasticFruits")
          .Map<Banana>("FantasticFruits")
          .Map<Strawberry>("CommonFruits");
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
In the above example, all mappings of class **FuitsMapper** come into **MyMapper**

# Setting into RavenDB DocumentStore
```csharp
public class RavenDBContextExample
{
    private readonly MyMapper myMapper = new MyMapper();

    public RavenDBContextExample()
    {
        using(IDocumentStore store = new DocumentStore
        {
                Urls = new[] { "your_RavenDB_server_URL" },
                Database = "your_RavenDB_database_name",
                
                /* Here you set the collection mapper */
                Conventions = {
                    FindCollectionName = (type) => myMapper.FindCollectionBy(type)
                }

        }.Initialize())
    }
}
```