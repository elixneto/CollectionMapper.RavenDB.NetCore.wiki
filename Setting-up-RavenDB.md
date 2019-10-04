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
If some classes are not mapped, the **DocumentConvention.DefaultGetCollectionNames** is used instead