`Outcome` type can implicitly cast from any type. Therefore, in most cases simply declaring your function to return an `Outcome` should be sufficient.

e.g.
```C#
public Outcome<int> Add(int a, int b)
{
  return a + b;
}
```