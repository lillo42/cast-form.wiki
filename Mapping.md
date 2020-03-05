How  to mapping:

Let suppose we have this class to map, all property have same name and type:
```c#
public class Foo
{
    public int Id { get; set; }
    public string Text { get; set; }
}

public class Bar
{
    public int Id { get; set; }
    public string Text { get; set; }
}
```
So to map it on console Application:
```c#
var mapper = new MapperBuilder()
    .AddMapper<Bar, Foo>() // Create the mapper
    .Reverse() // To map Foo -> Bar
    .Build(); // It return a instance of IMapper (It should be single for all application

var bar = new Bar();
...
var foo = mapper.Map<Foo>(bar); // Now Bar was convert to Foo

```

