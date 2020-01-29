Cast form don't reflection to map one object to another instance of we create a object to mapper.

see:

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