## String

#### HasValue
```c#
bool HasValue(this string source)
```

#### IsBlank
```c#
bool IsBlank(this string source)
```

#### IsNullOrWhiteSpace
```c#
bool IsNullOrWhiteSpace(this string source)
```

#### ToInt
```c#
int ToInt(this string source, int defaultValue = 0)
```

#### ToDecimal
```c#
decimal ToDecimal(this string source, decimal defaultValue = 0)
```

#### ToFloat
```c#
float ToFloat(this string source, float defaultValue = 0)
```

#### ToDouble
```c#
double ToDouble(this string source, double defaultValue = 0)
```

#### RemoveWhiteSpace
```c#
string RemoveWhiteSpace(this string source)
```

#### UpperCaseWords
```c#
string UpperCaseWords(this string source)
```

#### CameliseWords
```c#
string CameliseWords(this string source)
```

#### ToEnum
```c#
T ToEnum<T>(this string source, bool ignoreCase = true)
```


#### Contains
```c#
bool Contains(this string source, string find, StringComparison comparison)
```


#### Truncate
```c#
string Truncate(this string source, int maxLength)
```


#### TrimStart
```c#
string TrimStart(this string source, string find)
```


#### TrimEnd
```c#
string TrimEnd(this string source, string find)
```


#### Trim
```c#
string Trim(this string source, string find)
```

#### Parse
```c#
T Parse<T>(this string source, T defaultValue = default(T))
```