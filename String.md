## String

#### HasValue
```c#
bool HasValue(this string source)
```

Returns true if the string is not null and not an empty string

#### IsBlank
```c#
bool IsBlank(this string source)
```

Returns true if the string is null or an empty string

#### IsNullOrWhiteSpace
```c#
bool IsNullOrWhiteSpace(this string source)
```

Returns true if the string is null, an empty string or only consists of white space characters


#### ToInt
```c#
int ToInt(this string source, int defaultValue = 0)
```

Returns the string parsed as an int, if the string cannot be parsed returns the defaultValue supplied.

#### ToDecimal
```c#
decimal ToDecimal(this string source, decimal defaultValue = 0)
```

Returns the string parsed as an decimal, if the string cannot be parsed returns the defaultValue supplied.

#### ToFloat
```c#
float ToFloat(this string source, float defaultValue = 0)
```

Returns the string parsed as an float, if the string cannot be parsed returns the defaultValue supplied.

#### ToDouble
```c#
double ToDouble(this string source, double defaultValue = 0)
```

Returns the string parsed as an double, if the string cannot be parsed returns the defaultValue supplied.

#### RemoveWhiteSpace
```c#
string RemoveWhiteSpace(this string source)
```

Returns a the input with all white space characters removed

#### UpperCaseWords
```c#
string UpperCaseWords(this string source)
```

Returns the input with the first letter of each work capitalised

#### CameliseWords
```c#
string CameliseWords(this string source)
```

Returns the input which has the first letter of each word capitalised and then all white space characters removed

#### ToEnum
```c#
T ToEnum<T>(this string source, bool ignoreCase = true)
```

Tried to parse the string input into the matching Enum value

#### Contains
```c#
bool Contains(this string source, string find, StringComparison comparison)
```

Returns true if the input contains the 'find' parameter based on the StringComparison used

#### Truncate
```c#
string Truncate(this string source, int maxLength)
```

Returns the input truncated to the maxLength. If the maxLength is larger than the length of the input the whole input is returned

#### TrimStart
```c#
string TrimStart(this string source, string find)
```

Returns the input with all instances of supplied 'find' parameter located at the beginning of the input removed


#### TrimEnd
```c#
string TrimEnd(this string source, string find)
```

Returns the input with all instances of supplied 'find' parameter located at the end of the input removed

#### Trim
```c#
string Trim(this string source, string find)
```

Returns the input with all instances of supplied 'find' parameter located at the beginning or end of the input removed

#### Parse
```c#
T Parse<T>(this string source, T defaultValue = default(T))
```

Returns the parsed input as T or default value if parsing fails.  
_Note: This uses the static TryParse method on supplied type_

##### Examples:

```c#

string input = "123";
int result = input.Parse<int>();

// result = 123

string input = "123A";
int result = input.Parse<int>(5);

// result = 5

string input = new DateTime(2017, 01, 01).ToShortDateString();
DateTime result = input.Parse<DateTime>();

// result = "01/01/2017" (Will be different based on your culture settings)
```