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

#### IsBetween
```c#
bool IsBetween<T>(this T source, T min, T max, bool inclusive = true)
```

Returns true if the value is between the min and max. If the value is on the boundary and inclusive is true then the result will be true, if inclusive is set to false then will return false