## ICollection

#### UpdateCollection
```c#
void UpdateCollection<T>(this ICollection<T> source, ICollection<T> updatedCollection)
```

Updates the 'source' collection from the 'updatedCollection', removes items not in updatedCollection, adds items in updatedCollection which are not in source.

#### AddRange
```c#
void AddRange<T, S>(this ICollection<T> source, params S[] values)
```

Adds each item in 'values' to the source collection