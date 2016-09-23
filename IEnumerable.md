#### DoesNotContain
```c#
bool DoesNotContain<T>(this IEnumerable<T> source, T item)
```

Returns true if the IEnumerable<T> does not contain the supplied item

#### None
```c#
bool None<T>(this IEnumerable<T> source)
bool None<T>(this IEnumerable<T> source, Func<T, bool> predicate)
```

Returns true if the IEnumerable<T> contains no elements

#### IsNullOrEmpty
```c#
bool IsNullOrEmpty<T>(this IEnumerable<T> source)
```

Returns true if the IEnumerable<T> is either null, or contains no elements

#### DistinctBy
```c#
IEnumerable<TSource> DistinctBy<TSource, TKey>(this IEnumerable<TSource> source, Func<TSource, TKey> keySelector)
```

Returns an IEnumerable<TSource> containing distinct elements based on your key selector.

##### Example:

```c#

var people = '...'

var results = people.DistinctBy(person => person.Id);

```

#### Chunk
```c#
IEnumerable<IEnumerable<T>> Chunk<T>(this IEnumerable<T> source, int chunkSize)
```

Returns an IEnumerable<IEnumerable<T>> where the 'source' has been split into chunks of smaller IEnumerable<T>s

##### Example:

```c#

var list = new List<int> { 1, 2, 3, 4, 5, 6, 7, 8, 9 };

var chunks = list.Chunk(2);

// chunks
//     IEnumerable<int> -> [1, 2]
//     IEnumerable<int> -> [3, 4]
//     IEnumerable<int> -> [5, 6] 
//     IEnumerable<int> -> [7, 8]
//     IEnumerable<int> -> [9]

```

#### Slice
```c#
IEnumerable<T> Slice<T>(this IEnumerable<T> source, int startIndex, int take)
```

Returns a copy of a part of an IEnumerable<T>

##### Example:

```c#

var list = new List<int> { 1, 2, 3, 4, 5, 6, 7, 8, 9 };

var slice = list.Slice(2, 5);

// slice -> [ 3, 4, 5, 6, 7, 8 ];

```

#### NotIn
```c#
IEnumerable<T> NotIn<T>(this IEnumerable<T> source, IEnumerable<T> list)
IEnumerable<T> NotIn<T, TKey>(this IEnumerable<T> source, IEnumerable<T> list, Func<T, TKey> keySelector)
```

Returns an IEnumerable<T> where the items in source do NOT exist in the supplied list. You can also pass a key selector if required.

#### ToString
```c#
string ToString(this IEnumerable<T> source, IEnumerable<T> list, string separator);=
string ToString(this IEnumerable<T> source, IEnumerable<T> list, Func<T, string> valueSelector, string separator)
```

Returns a string containing each item separated by your supplied separator. You can also supply a func to return the string value from the item.

##### Example:

```c#

var list = new List<int> { 1, 2, 3, 4, 5 };

var result = list.ToString(", ");

// result -> "1, 2, 3, 4, 5";

var list = new List<Person> { ... };

var result = list.ToString(person => $"Id: {person.Id} - Name: {person.FirstName} {person.LastName}", ", ");

// result -> "Id: 1 - Name: John Smith, Id: 2 - Name: Jane Doe";

```