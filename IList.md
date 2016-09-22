## IList

#### BinarySearch
```c#
T BinarySearch<T, TKey>(this IList<T> source, Func<T, TKey> keySelector, TKey key) where TKey : IComparable<TKey>
```