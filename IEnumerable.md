## IEnumerable

#### DoesNotContain
```c#
bool DoesNotContain<T>(this IEnumerable<T> source, T item)
```

#### None
```c#
bool None<T>(this IEnumerable<T> source)
bool None<T>(this IEnumerable<T> source, Func<T, bool> predicate)
```

#### IsNullOrEmpty
```c#
bool IsNullOrEmpty<T>(this IEnumerable<T> source)
```


#### DistinctBy
```c#
IEnumerable<TSource> DistinctBy<TSource, TKey>(this IEnumerable<TSource> source, Func<TSource, TKey> keySelector)
```

#### Chunk
```c#
IEnumerable<IEnumerable<T>> Chunk<T>(this IEnumerable<T> source, int chunkSize)
```


#### Slice
```c#
IEnumerable<T> Slice<T>(this IEnumerable<T> source, int startIndex, int take)
```


#### NotIn
```c#
IEnumerable<T> NotIn<T>(this IEnumerable<T> source, IEnumerable<T> list)
IEnumerable<T> NotIn<T, TKey>(this IEnumerable<T> source, IEnumerable<T> list, Func<T, TKey> keySelector)
```