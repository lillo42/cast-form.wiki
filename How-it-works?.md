Cast form don't reflection to map one object to another instance of we create a object to mapper.

### Same type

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

public class MapFooToBar : IMap<Foo, Bar>
{
   public Bar Map(Foo source)
   {
      return new Bar 
      {
         Id = source.Id,
         Text = source.Text
      }
   }
}
```

### Different type

```c#
public class Foo
{
    public int Id { get; set; }
}

public class Bar
{
    public long Id { get; set; }
}

public class MapFooToBar : IMap<Foo, Bar>
{
   public Bar Map(Foo source)
   {
      return new Bar 
      {
         Id = Convert.ToInt64(source.Id)
      }
   }
}
```


### With Nullable Type

Souce nullable and destiny not:

```c#
public class Foo
{
    public int? Id { get; set; }
}

public class Bar
{
    public int Id { get; set; }
}

public class MapFooToBar : IMap<Foo, Bar>
{
   public Bar Map(Foo source)
   {
      return new Bar 
      {
         Id = source.Id ?? 0
      }
   }
}
```

### Souce not nullable and destiny nullable

```c#
public class Foo
{
    public int Id { get; set; }
}

public class Bar
{
    public int? Id { get; set; }
}

public class MapFooToBar : IMap<Foo, Bar>
{
   public Bar Map(Foo source)
   {
      return new Bar 
      {
         Id = source.Id
      }
   }
}
```

### Both nullable and different type

```c#
public class Foo
{
    public int Id { get; set; }
}

public class Bar
{
    public long? Id { get; set; }
}

public class MapFooToBar : IMap<Foo, Bar>
{
   public Bar Map(Foo source)
   {
      return new Bar 
      {
         Id = source.Id.HasValue ? new long?(source.Id.Value) : null
      }
   }
}
```
