
# The `datetime` Module

> [!summary] TL;DR
> `datetime` gives you **immutable objects** for dates and times: `date`, `time`, `datetime` and the duration type `timedelta`. You format them with `strftime()` (object → string) and parse with `strptime()` (string → object). The small `time` module works with **seconds since the epoch** (a `float`). In `weekday()` **Monday = 0**; in `isoweekday()` Monday = 1.

```python
from datetime import date, time, datetime, timedelta
```

> [!note] All examples were run on Python 3.13 with the clock in UTC. 2027-02-15 is a **Monday**.

## 1. The four classes

| Class | Holds | Example constructor |
|---|---|---|
| `date` | year, month, day | `date(2027, 2, 15)` |
| `time` | hour, minute, second, microsecond | `time(14, 5, 9)` |
| `datetime` | date + time | `datetime(2027, 2, 15, 9, 30)` |
| `timedelta` | a **duration** (difference) | `timedelta(days=14)` |

> [!tip] Name clash
> The module **and** a class are both called `datetime`. With `import datetime` you must write `datetime.datetime.now()` and `datetime.date.today()`. With `from datetime import datetime` you write `datetime.now()`.

All of them are **immutable**. You can't assign to an attribute:

```python
d = date(2027, 2, 15)
d.year = 2028   # AttributeError: attribute 'year' of 'datetime.date' objects is not writable
```

`datetime` is a **subclass** of `date`: `issubclass(datetime, date)` → `True` (but not the other way round).

## 2. `date`

```python
d = date(2027, 2, 15)
print(d)                 # 2027-02-15        (str() = ISO format)
print(repr(d))           # datetime.date(2027, 2, 15)
print(d.year, d.month, d.day)   # 2027 2 15
```

| Way to create | Example | Result |
|---|---|---|
| Constructor | `date(2027, 2, 15)` | `2027-02-15` |
| Today | `date.today()` | the current local date |
| From a timestamp | `date.fromtimestamp(0)` | `1970-01-01` (local time) |
| From an ISO string | `date.fromisoformat('2027-02-15')` | `2027-02-15` |

Invalid values raise **`ValueError`**:

```python
date(2027, 2, 29)    # ValueError: day is out of range for month (2027 isn't leap)
date(2027, 13, 1)    # ValueError: month must be in 1..12
```

### `weekday()` vs `isoweekday()`

| Method | Monday | Sunday |
|---|---|---|
| `weekday()` | **0** | **6** |
| `isoweekday()` | **1** | **7** |

```python
d = date(2027, 2, 15)            # a Monday
print(d.weekday(), d.isoweekday())   # 0 1
```

### `isoformat()` and `replace()`

```python
print(d.isoformat())             # '2027-02-15'   (a str)
print(d.replace(day=28))         # 2027-02-28     -> a NEW object
print(d)                         # 2027-02-15     -> the original is unchanged
d.replace(day=30)                # ValueError: day is out of range for month
```

> [!warning] `replace()` returns a new object
> `d.replace(year=2030)` alone does nothing useful; you need `d = d.replace(year=2030)`.

## 3. `time`

```python
t = time(14, 5, 9)
print(t, t.hour, t.minute, t.second)   # 14:05:09 14 5 9
print(time())                          # 00:00:00  (all arguments default to 0)
print(time(14, 5, 9, 123))             # 14:05:09.000123  (4th arg = microseconds!)
time(24, 0)                            # ValueError: hour must be in 0..23
```

A `time` object has **no date** and no `today()` method.

## 4. `datetime`

```python
dt = datetime(2027, 2, 15, 9, 30)
print(dt)              # 2027-02-15 09:30:00   (str uses a SPACE)
print(dt.isoformat())  # 2027-02-15T09:30:00   (isoformat uses a 'T')
print(dt.date())       # 2027-02-15
print(dt.time())       # 09:30:00
```

| Method | Gives |
|---|---|
| `datetime.now()` | current local date and time |
| `datetime.today()` | same as `now()` with no tz |
| `datetime.fromtimestamp(ts)` | local datetime from epoch seconds |
| `dt.timestamp()` | epoch seconds as `float` |
| `datetime.combine(d, t)` | joins a `date` and a `time` |
| `datetime.strptime(s, fmt)` | parses a string |

Missing time fields default to 0: `datetime(2027, 2, 15)` → `2027-02-15 00:00:00`. Year, month and day are **required**.

## 5. `strftime()` and `strptime()`

- `strftime(format)` = **f**ormat → object **to string**. It's an **instance** method.
- `strptime(string, format)` = **p**arse → string **to `datetime`**. It's a **class** method of `datetime` (`date` has no `strptime`).

```python
dt = datetime(2027, 2, 15, 9, 30)
print(dt.strftime('%Y/%m/%d %H:%M:%S'))    # 2027/02/15 09:30:00

print(datetime.strptime('15/02/2027 09:30', '%d/%m/%Y %H:%M'))
# 2027-02-15 09:30:00

datetime.strptime('2027-02-15', '%Y/%m/%d')
# ValueError: time data '2027-02-15' does not match format '%Y/%m/%d'
```

### Format codes to know (for `2027-02-15 09:30:00`, a Monday)

| Code        | Meaning                              | Output      |
| ----------- | ------------------------------------ | ----------- |
| `%Y`        | 4-digit year                         | `2027`      |
| `%y`        | 2-digit year                         | `27`        |
| `%m`        | month, zero-padded                   | `02`        |
| `%B`        | full month name                      | `February`  |
| `%b`        | abbreviated month                    | `Feb`       |
| `%d`        | day of month                         | `15`        |
| `%j`        | day of the year                      | `046`       |
| `%H`        | hour, 24h                            | `09`        |
| `%I`        | hour, 12h                            | `09`        |
| `%p`        | AM / PM                              | `AM`        |
| `%M`        | **minute**                           | `30`        |
| `%S`        | second                               | `00`        |
| `%A`        | full weekday                         | `Monday`    |
| `%a`        | abbreviated weekday                  | `Mon`       |
| `%w`        | weekday, **Sunday = 0**              | `1`         |
| `%U` / `%W` | week of year (Sunday / Monday first) | `07` / `07` |

> [!danger] `%m` vs `%M`
> `%m` = **month**, `%M` = **minute**. Upper-case for the "bigger" thing is NOT a rule here; just memorize it. `%Y` (2027) vs `%y` (27) is the other classic.

> [!warning] `%w` is not `weekday()`
> `%w` counts **Sunday = 0**, Monday = 1. `weekday()` counts Monday = 0. For a Sunday: `strftime('%w')` → `'0'`, `weekday()` → `6`, `isoweekday()` → `7`.

`date.strftime()` accepts time codes too, and fills them with zeros: `date(2027, 2, 15).strftime('%d.%m.%Y %H:%M')` → `'15.02.2027 00:00'`.

## 6. `timedelta`

```python
timedelta(days=0, seconds=0, microseconds=0, milliseconds=0, minutes=0, hours=0, weeks=0)
```

Internally it stores **only** `days`, `seconds` (0 to 86399) and `microseconds`. Everything else is converted.

```python
td = timedelta(weeks=2, days=3, hours=5, minutes=30, seconds=10)
print(td)                   # 17 days, 5:30:10
print(td.days)              # 17
print(td.seconds)           # 19810       (5*3600 + 30*60 + 10, NOT 10!)
print(td.total_seconds())   # 1488610.0   (float, everything)
print(repr(td))             # datetime.timedelta(days=17, seconds=19810)
```

> [!warning] There is no `td.hours`, `td.minutes` or `td.weeks` attribute
> Only `days`, `seconds`, `microseconds` → `AttributeError` otherwise.

Normalization examples:

```python
print(timedelta(hours=25))     # 1 day, 1:00:00
print(timedelta(minutes=-1))   # -1 day, 23:59:00   (days negative, seconds positive)
print(timedelta(days=1, hours=-1))  # 23:00:00
```

### What arithmetic is allowed

| Operation | Result |
|---|---|
| `date - date` | `timedelta` |
| `datetime - datetime` | `timedelta` |
| `date ± timedelta` | `date` |
| `datetime ± timedelta` | `datetime` |
| `timedelta ± timedelta` | `timedelta` |
| `timedelta * int/float`, `timedelta / number` | `timedelta` |
| `timedelta / timedelta` | `float` |
| `timedelta // timedelta` | `int` |
| `date < date`, `==`, ... | `bool` |

| **Not** allowed | Error |
|---|---|
| `date + date` | `TypeError` |
| `date + 1` (an `int`) | `TypeError` |
| `timedelta + 1` | `TypeError` |
| `datetime - date` | `TypeError` |
| `time + timedelta` / `time - time` | `TypeError` |

```python
d = date(2027, 2, 15)
print(date(2027, 3, 1) - d)          # 14 days, 0:00:00
print(d + timedelta(days=14))        # 2027-03-01
print(d - timedelta(weeks=1))        # 2027-02-08
print(date(2028, 2, 28) + timedelta(days=1))   # 2028-02-29  (leap year)
print(datetime(2027, 12, 31, 23, 59) + timedelta(minutes=1))  # 2028-01-01 00:00:00
```

> [!danger] A `date` ignores hours in a `timedelta`
> `date(2027, 2, 15) + timedelta(hours=23)` → `2027-02-15` (only whole days count). With `hours=24` → `2027-02-16`.

## 7. The `time` module (seconds since the epoch)

The **epoch** is `1970-01-01 00:00:00 UTC`.

| Function | Returns | Example |
|---|---|---|
| `time.time()` | `float` seconds since epoch | `1797000000.123` |
| `time.sleep(s)` | `None` (pauses `s` seconds; `s` may be a float) | |
| `time.ctime(s=now)` | readable `str` | `time.ctime(0)` → `'Thu Jan  1 00:00:00 1970'` (UTC) |
| `time.gmtime(s=now)` | `struct_time` in **UTC** | |
| `time.localtime(s=now)` | `struct_time` in **local** time | |
| `time.mktime(struct)` | `float` seconds (inverse of `localtime`) | |
| `time.asctime(struct)` | readable `str` | |
| `time.strftime(fmt, struct)` | formatted `str` | |

`struct_time` fields: `tm_year, tm_mon, tm_mday, tm_hour, tm_min, tm_sec, tm_wday, tm_yday, tm_isdst`. Here too **`tm_wday`: Monday = 0** (1970-01-01 was a Thursday → `tm_wday=3`), and `tm_yday` starts at 1.

> [!warning] `import time` vs `from datetime import time`
> They're different things. If you do both, the last import wins the name `time`.

## 8. Common PCAP trick questions

| Code | Output / result | Why |
|---|---|---|
| `date(2027, 2, 15).weekday()` | `0` | Monday = 0 |
| `date(2027, 2, 15).isoweekday()` | `1` | Monday = 1 |
| `date(2027, 2, 14).strftime('%w')` | `'0'` | `%w`: Sunday = 0 |
| `print(datetime(2027,2,15,9,30))` | `2027-02-15 09:30:00` | `str` uses a space |
| `datetime(2027,2,15,9,30).isoformat()` | `'2027-02-15T09:30:00'` | `T` separator |
| `date(2027, 2, 29)` | `ValueError` | 2027 isn't leap |
| `date(2027,3,1) - date(2027,2,15)` | `timedelta(days=14)` | date − date |
| `date(2027,3,1) + date(2027,2,15)` | `TypeError` | can't add dates |
| `date.today() + 1` | `TypeError` | need a `timedelta` |
| `timedelta(hours=26).seconds` | `7200` | 1 day + 2 h → seconds is only the 2 h |
| `timedelta(seconds=90).seconds` | `90` | under one day |
| `timedelta(days=10) // timedelta(days=3)` | `3` | an `int` |
| `timedelta(days=10) / timedelta(days=4)` | `2.5` | a `float` |
| `dt.strftime('%M')` for 09:30 | `'30'` | `%M` = minute |
| `type(time.time())` (time module) | `float` | |

## 9. Quick reference

| Name | Does | Returns |
|---|---|---|
| `date(y, m, d)` | create a date | `date` |
| `date.today()` | current date | `date` |
| `date.fromtimestamp(ts)` | date from epoch seconds | `date` |
| `d.weekday()` / `d.isoweekday()` | Mon=0..Sun=6 / Mon=1..Sun=7 | `int` |
| `d.isoformat()` | `'YYYY-MM-DD'` | `str` |
| `d.replace(...)` | copy with fields changed | new object |
| `obj.strftime(fmt)` | format | `str` |
| `datetime.strptime(s, fmt)` | parse | `datetime` |
| `datetime.now()` / `today()` | now | `datetime` |
| `timedelta(...)` | duration | `timedelta` (`.days`, `.seconds`, `.microseconds`, `.total_seconds()`) |
| `time.time()` | epoch seconds | `float` |
| `time.sleep(s)` | pause | `None` |
| `time.ctime(s)` | readable string | `str` |
| `time.gmtime(s)` / `localtime(s)` | UTC / local | `struct_time` |
| `time.mktime(st)` | inverse of `localtime` | `float` |

---

## 10. Quiz

> [!question]- Q1. What is printed?
> ```python
> from datetime import date
> d = date(2027, 2, 15)
> print(d.weekday(), d.isoweekday())
> ```
> > [!success]- Answer
> > `0 1`. 2027-02-15 is a Monday: `weekday()` counts from 0, `isoweekday()` from 1.

> [!question]- Q2. What is printed?
> ```python
> from datetime import datetime
> dt = datetime(2027, 3, 5, 14, 7)
> print(dt.strftime('%y-%m-%d %H:%M'))
> ```
> A. `2027-03-05 14:07`
> B. `27-03-05 14:07`
> C. `27-07-05 14:03`
> D. `27-3-5 14:7`
> > [!success]- Answer
> > **B**. `%y` = 2-digit year, `%m` = month (zero-padded), `%M` = minute.

> [!question]- Q3. What happens?
> ```python
> from datetime import date
> print(date(2027, 2, 1) + date(2027, 1, 1))
> ```
> A. `2027-03-01`
> B. `4054-03-02`
> C. `TypeError`
> D. `ValueError`
> > [!success]- Answer
> > **C**. You can subtract two dates (→ `timedelta`) but not add them.

> [!question]- Q4. What is printed?
> ```python
> from datetime import timedelta
> td = timedelta(days=1, hours=3, minutes=20)
> print(td.days, td.seconds)
> ```
> > [!success]- Answer
> > `1 12000`. `seconds` holds only the part under one day: 3 × 3600 + 20 × 60 = 12000.

> [!question]- Q5. What is printed?
> ```python
> from datetime import date, timedelta
> d = date(2028, 2, 27)
> d.replace(day=1)
> print(d + timedelta(days=2))
> ```
> > [!success]- Answer
> > `2028-02-29`. `replace()` returns a new object that is thrown away, so `d` is still the 27th; 2028 is a leap year.

> [!question]- Q6. What is printed?
> ```python
> from datetime import datetime
> d = datetime.strptime('05/02/2027', '%d/%m/%Y')
> print(d.month, d.hour)
> ```
> > [!success]- Answer
> > `2 0`. Day comes first in the format, so month is 2. Missing time fields default to 0.

> [!question]- Q7. Which expression is **valid** (doesn't raise an exception)?
> A. `datetime(2027, 2, 15) - date(2027, 2, 1)`
> B. `timedelta(days=1) + 1`
> C. `timedelta(days=7) / timedelta(days=2)`
> D. `time(10, 0) - time(9, 0)`
> > [!success]- Answer
> > **C** → `3.5` (a `float`). A, B and D all raise `TypeError`.

> [!question]- Q8. What is printed?
> ```python
> from datetime import datetime
> a = datetime(2027, 1, 31, 22, 0)
> b = datetime(2027, 2, 1, 1, 30)
> diff = b - a
> print(diff, diff.days)
> ```
> > [!success]- Answer
> > `3:30:00 0`. Only 3.5 hours passed, so `days` is `0` even though the calendar date changed.

> [!question]- Q9. What is printed?
> ```python
> import datetime
> print(datetime.date(2027, 1, 1) < datetime.date(2026, 12, 31))
> print(datetime.datetime(2027, 1, 1))
> ```
> > [!success]- Answer
> > `False` then `2027-01-01 00:00:00`. Dates compare chronologically; with `import datetime` the class is `datetime.datetime`, and missing time fields are 0.

> [!question]- Q10. What is printed?
> ```python
> from datetime import timedelta
> print(timedelta(minutes=-30))
> ```
> A. `-0:30:00`
> B. `-30 minutes`
> C. `-1 day, 23:30:00`
> D. `0:30:00`
> > [!success]- Answer
> > **C**. A negative timedelta is normalized: `days` becomes `-1` and `seconds` stays positive.

> [!question]- Q11. What is printed?
> ```python
> from datetime import datetime
> dt = datetime(2027, 2, 15, 9, 30)
> print(dt.strftime('%A %d %B'))
> ```
> > [!success]- Answer
> > `Monday 15 February`. `%A` = full weekday, `%B` = full month name.

> [!question]- Q12. What is printed? (2027-02-21 is a Sunday)
> ```python
> from datetime import date
> d1 = date.fromisoformat('2027-02-15')
> d2 = date(2027, 2, 21)
> print(d1.isoweekday() + d2.weekday())
> ```
> > [!success]- Answer
> > `7`. Monday `isoweekday()` = 1, Sunday `weekday()` = 6.

---

**Related:** [[PCAP - calendar Module]] · [[PCAP - os Module]] · [[Modules and Packages]] · [[Exceptions]]
