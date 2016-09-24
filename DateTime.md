#### IsWorkingDay
```c#
bool IsWorkingDay(this DateTime source)
```

Returns if the day is a working day based on the standard Mon-Fri working pattern.

#### IsWeekend
```c#
bool IsWeekend(this DateTime source)
```

Returns if the day is a weekend, based on the standard Saturday/Sunday weekend

#### NextWorkingDay
```c#
DateTime NextWorkingDay(this DateTime source)
```

Returns the next working day after the supplied date

#### MonthsBetween
```c#
int MonthsBetween(this DateTime source)
int MonthsBetween(this DateTime source, DateTime comparison)
```
Returns the number of months between the two dates

#### YearsBetween
```c#
int MonthsBetween(this DateTime source)
int YearsBetween(this DateTime source, DateTime comparison)
```
Returns the number of years between the two dates

#### ToReadableTime
```c#
string ToReadableTime(this DateTime source)
```

Returns the amount of time passed from the supplied DateTime in a human friendly format, e.g. 2 hours ago.

#### Age
```c#
Age Age(this DateTime source)
Age Age(this DateTime source, DateTime since)
```

Returns an Age object which contains the Years, Months and Days from today or from the supplied 'since' date

#### ToEpoch
```c#
long ToEpoch(this DateTime source)
```

Returns the supplied DateTime as a UNIX timestamp