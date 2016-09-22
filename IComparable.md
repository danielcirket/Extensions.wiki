## IComparableExtensions

#### Clamp
```c#
T Clamp<T>(this T source, T min, T max)
```

Returns the source value if between the min and max, or returns either the min or max depending on which bound source is outside.

##### Example:

```c#
int x = 5;
int result = x.Clamp(1, 2);

// result = 2

int x = 5;
int result = x.Clamp(1, 10);

// result = 5

int x = 5;
int result = x.Clamp(9, 10);

// result = 9
```

