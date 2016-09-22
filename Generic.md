## Generic

#### IsAnyOf
```c#
bool IsAnyOf<T>(this T source, params T[] list)
```

Returns true if the 'source' is one of the list items

#### IsNull
```c#
bool IsNull<T>(this T source)
```

Returns true if the 'source' is null

#### AsDictionary
```c#
IDictionary<string, object> AsDictionary(this object source, BindingFlags bindingAttr = BindingFlags.Public | BindingFlags.Instance)
```

Returns a dictionary representation of an object where the properties become the keys and the property values become the corresponding values