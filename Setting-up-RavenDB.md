```csharp
public class RavenDBContextExample
{
    private readonly MyMapper myMapper = new MyMapper();
    
    /* Ignoring private properties */
    myMapper.IncludeNonPublicProperties(false);

    public RavenDBContextExample()
    {
        using(IDocumentStore store = new DocumentStore
        {
                Urls = new[] { "your_RavenDB_server_URL" },
                Database = "your_RavenDB_database_name",
                
                Conventions = {
                    /* Here you set the collection mapper */
                    FindCollectionName = (type) => myMapper.FindCollectionBy(type),
                    
                    /* Here you can use the contract resolver to ignore the private properties */
                    Serialization = new NewtonsoftJsonSerializationConventions
                    {
                        JsonContractResolver  = myCustomMapper.GetPropertiesContract()
                    }
                }

        }.Initialize())
    }
}
```