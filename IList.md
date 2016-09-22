## IList

#### BinarySearch
```c#
T BinarySearch<T, TKey>(this IList<T> source, Func<T, TKey> keySelector, TKey key) where TKey : IComparable<TKey>
```

Performs a binary search based on the keySelector and returns T which matches the supplied key parameter.  
_Note: This will throw a ```KeyNotFoundException``` if there are no matching elements_