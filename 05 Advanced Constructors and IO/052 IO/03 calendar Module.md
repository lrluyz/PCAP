
# The `calendar` Module

> [!summary] TL;DR
> `calendar` prints and computes calendars: `calendar()`, `month()`, `prmonth()`, `weekday()`, `isleap()`, `leapdays()`, `weekheader()`, `monthrange()`, plus the classes `Calendar` (data), `TextCalendar` (text) and `HTMLCalendar` (HTML). Weekdays are numbered **Monday = 0 ... Sunday = 6**, exactly like `date.weekday()`. Functions starting with `pr` **print and return `None`**.

```python
import calendar
```

> [!note] All examples were run on Python 3.13. February 2027 starts on a **Monday** and has 28 days, which makes it a good test month. December 2026 starts on a Tuesday.

## 1. Printing calendars

| Function | Does | Returns |
|---|---|---|
| `calendar.calendar(year)` | whole year as text (3 months per row) | `str` |
| `calendar.prcal(year)` | prints the year | `None` |
| `calendar.month(year, month)` | one month as text | `str` |
| `calendar.prmonth(year, month)` | prints the month | `None` |

```python
print(calendar.month(2027, 2))
```
```
   February 2027
Mo Tu We Th Fr Sa Su
 1  2  3  4  5  6  7
 8  9 10 11 12 13 14
15 16 17 18 19 20 21
22 23 24 25 26 27 28
```

> [!danger] `month()` vs `prmonth()`
> `print(calendar.prmonth(2027, 2))` prints the calendar **and then `None`**. Same for `prcal()`.

## 2. First day of the week

By default weeks start on **Monday** (`calendar.firstweekday()` → `0`). Constants: `calendar.MONDAY` = 0 ... `calendar.SUNDAY` = 6.

```python
calendar.setfirstweekday(calendar.SUNDAY)    # or setfirstweekday(6)
print(calendar.month(2027, 2))
```
```
   February 2027
Su Mo Tu We Th Fr Sa
    1  2  3  4  5  6
 7  8  9 10 11 12 13
14 15 16 17 18 19 20
21 22 23 24 25 26 27
28
```

`calendar.setfirstweekday(7)` → `calendar.IllegalWeekdayError` (a subclass of `ValueError`).

> [!note] `setfirstweekday()` only changes how **calendars are displayed** (and `weekheader`). It does **not** change `calendar.weekday()`: Monday is still `0`.

## 3. Useful functions

```python
print(calendar.weekday(2027, 2, 15))   # 0  -> Monday (same as date.weekday())
print(calendar.isleap(2028))           # True
print(calendar.isleap(1900))           # False (divisible by 100, not by 400)
print(calendar.isleap(2000))           # True  (divisible by 400)
print(calendar.leapdays(2000, 2024))   # 6  -> 2000, 04, 08, 12, 16, 20 (2024 NOT included)
print(calendar.leapdays(2000, 2025))   # 7
print(calendar.monthrange(2027, 2))    # (calendar.MONDAY, 28)  ~ (0, 28): first weekday, number of days
print(calendar.monthcalendar(2027, 2)[0])  # [1, 2, 3, 4, 5, 6, 7]  (list of weeks; 0 = day outside month)
```

> [!tip] Leap year rule
> Divisible by 4 → leap, **except** divisible by 100 → not leap, **except** divisible by 400 → leap.
> `leapdays(y1, y2)` counts in the range **[y1, y2)**, like `range()`: the end year is excluded.

### `weekheader(n)`

Returns a `str` with the weekday names, each **`n` characters** wide.

```python
calendar.weekheader(1)   # 'M T W T F S S'
calendar.weekheader(2)   # 'Mo Tu We Th Fr Sa Su'
calendar.weekheader(3)   # 'Mon Tue Wed Thu Fri Sat Sun'
calendar.weekheader(9)   # full names, centered: '  Monday   Tuesday  ...'
```

It respects `setfirstweekday()`: after `setfirstweekday(6)`, `weekheader(2)` → `'Su Mo Tu We Th Fr Sa'`.

### Name sequences

```python
calendar.day_name[0]      # 'Monday'
calendar.day_abbr[0]      # 'Mon'
calendar.month_name[1]    # 'January'
calendar.month_name[0]    # ''   -> index 0 is an empty string, so months match 1..12
calendar.month_abbr[2]    # 'Feb'
len(calendar.month_name)  # 13
```

### Errors

| Call | Exception |
|---|---|
| `calendar.month(2027, 13)` | `calendar.IllegalMonthError` (subclass of `ValueError` **and** `IndexError`) |
| `calendar.weekday(2027, 2, 30)` | `ValueError` (day out of range) |
| `calendar.setfirstweekday(7)` | `calendar.IllegalWeekdayError` (subclass of `ValueError`) |

## 4. The `Calendar` classes

| Class | Purpose |
|---|---|
| `calendar.Calendar(firstweekday=0)` | **data** only: iterators and lists, no formatting |
| `calendar.TextCalendar(firstweekday=0)` | subclass of `Calendar`; plain-text output (`formatmonth`, `prmonth`, `formatyear`, `pryear`) |
| `calendar.HTMLCalendar(firstweekday=0)` | subclass of `Calendar`; HTML output (`formatmonth`, `formatyear`, `formatyearpage`) |

> [!note] The constructor's `firstweekday` is local to the object. It ignores (and doesn't change) the global `setfirstweekday()`.

### `Calendar` iterators

All iterators return **whole weeks**, so they include days from the previous/next month to fill the first and last week.

| Method | Yields |
|---|---|
| `iterweekdays()` | weekday numbers for one week, starting at `firstweekday` |
| `itermonthdates(y, m)` | `datetime.date` objects |
| `itermonthdays(y, m)` | `int` day numbers; **`0`** for days outside the month |
| `itermonthdays2(y, m)` | tuples `(day, weekday)`; day `0` outside |
| `itermonthdays3(y, m)` | tuples `(year, month, day)` |
| `itermonthdays4(y, m)` | tuples `(year, month, day, weekday)` |
| `monthdatescalendar(y, m)` | list of weeks, each a list of 7 `date` objects |
| `monthdayscalendar(y, m)` | list of weeks of `int`s |
| `monthdays2calendar(y, m)` | list of weeks of `(day, weekday)` tuples |

```python
c = calendar.Calendar()                      # Monday first
print(list(c.iterweekdays()))                # [0, 1, 2, 3, 4, 5, 6]
print(list(calendar.Calendar(6).iterweekdays()))  # [6, 0, 1, 2, 3, 4, 5]

# December 2026 starts on a Tuesday
print(list(c.itermonthdays(2026, 12))[:4])   # [0, 1, 2, 3]
print(list(c.itermonthdays2(2026, 12))[:3])  # [(0, 0), (1, 1), (2, 2)]
print(list(c.itermonthdates(2026, 12))[0])   # 2026-11-30   <- a November date!
print(len(list(c.itermonthdates(2026, 12)))) # 35 (5 full weeks)
```

> [!danger] `itermonthdates` vs `itermonthdays`
> For days outside the month, `itermonthdates` gives the **real date** of the neighbouring month (`2026-11-30`); `itermonthdays` gives **`0`**.

```python
tc = calendar.TextCalendar(calendar.SUNDAY)
s = tc.formatmonth(2027, 2)    # str, like calendar.month() but Sunday first
tc.prmonth(2027, 2)            # prints; returns None

hc = calendar.HTMLCalendar()
print(hc.formatmonth(2027, 2)[:64])
# <table border="0" cellpadding="0" cellspacing="0" class="month">
```

## 5. Common PCAP trick questions

| Code | Output / result | Why |
|---|---|---|
| `print(calendar.prmonth(2027, 2))` | calendar, then `None` | `pr*` returns `None` |
| `calendar.isleap(1900)` | `False` | century rule |
| `calendar.leapdays(2000, 2024)` | `6` | end excluded |
| `calendar.month_name[0]` | `''` | padding at index 0 |
| `calendar.weekday(2027, 2, 15)` after `setfirstweekday(6)` | `0` | display setting only |
| `list(calendar.Calendar(6).iterweekdays())[0]` | `6` | starts at Sunday |
| `calendar.weekday(2027, 2, 14)` | `6` | Sunday = 6 |
| `calendar.monthrange(2027, 2)` | `(calendar.MONDAY, 28)` (equals `(0, 28)`) | first weekday, days |
| `calendar.weekheader(3)` | `'Mon Tue Wed Thu Fri Sat Sun'` | width 3 |
| `calendar.month(2027, 13)` | `IllegalMonthError` | also a `ValueError` and `IndexError` |
| `calendar.setfirstweekday(7)` | `IllegalWeekdayError` | valid range 0..6 |
| `list(Calendar().itermonthdays(2026, 12))[0]` | `0` | day outside the month |
| `list(Calendar().itermonthdates(2026, 12))[0]` | `2026-11-30` | real neighbouring date |
| `type(HTMLCalendar().formatmonth(2027, 2))` | `str` | HTML as a string |

## 6. Quick reference

| Name | Does | Returns |
|---|---|---|
| `calendar.calendar(y)` / `prcal(y)` | year | `str` / `None` |
| `calendar.month(y, m)` / `prmonth(y, m)` | month | `str` / `None` |
| `calendar.setfirstweekday(n)` / `firstweekday()` | set / get display start | `None` / `int` |
| `calendar.weekday(y, m, d)` | day of week, Mon=0 | `int` |
| `calendar.isleap(y)` | leap year? | `bool` |
| `calendar.leapdays(y1, y2)` | leap years in `[y1, y2)` | `int` |
| `calendar.weekheader(n)` | day names, width `n` | `str` |
| `calendar.monthrange(y, m)` | (first weekday, days in month) | `tuple` |
| `calendar.monthcalendar(y, m)` | weeks as lists of ints | `list[list[int]]` |

---

## 7. Quiz

> [!question]- Q1. What is printed?
> ```python
> import calendar
> print(calendar.isleap(2100), calendar.leapdays(2020, 2028))
> ```
> > [!success]- Answer
> > `False 2`. 2100 is divisible by 100 but not 400. The range `[2020, 2028)` contains 2020 and 2024 only.

> [!question]- Q2. What is printed?
> ```python
> import calendar
> calendar.setfirstweekday(calendar.SUNDAY)
> print(calendar.weekheader(2))
> print(calendar.weekday(2027, 2, 15))
> ```
> > [!success]- Answer
> > `Su Mo Tu We Th Fr Sa` then `0`. `setfirstweekday` changes the header but `weekday()` still uses Monday = 0.

> [!question]- Q3. What is the output?
> ```python
> import calendar
> x = calendar.prmonth(2027, 2)
> print(x)
> ```
> A. Only the February calendar
> B. The February calendar, then `None`
> C. `None` only
> D. `TypeError`
> > [!success]- Answer
> > **B**. `prmonth()` prints and returns `None`. Use `calendar.month()` to get the string.

> [!question]- Q4. December 2026 starts on a Tuesday. What is printed?
> ```python
> import calendar
> c = calendar.Calendar()
> print(list(c.itermonthdays(2026, 12))[0], list(c.itermonthdates(2026, 12))[0])
> ```
> > [!success]- Answer
> > `0 2026-11-30`. The first week starts on Monday 30 November. `itermonthdays` shows it as `0`; `itermonthdates` shows the real date.

> [!question]- Q5. What is printed?
> ```python
> import calendar
> print(calendar.month_name[0] == '', len(calendar.day_name), calendar.monthrange(2027, 2)[1])
> ```
> > [!success]- Answer
> > `True 7 28`. `month_name[0]` is an empty string; `monthrange` returns `(first weekday, number of days)`.

> [!question]- Q6. What is printed?
> ```python
> import calendar
> print(calendar.monthrange(2028, 2))
> ```
> A. `(1, 29)`
> B. `(calendar.TUESDAY, 29)`
> C. `(29, 1)`
> D. `(calendar.TUESDAY, 28)`
> > [!success]- Answer
> > **B**. 1 February 2028 is a Tuesday and 2028 is a leap year. In Python 3.12+ the first item prints as a `calendar.TUESDAY` enum member, which equals `1` (so `monthrange(2028, 2) == (1, 29)` is `True`).

> [!question]- Q7. What is printed?
> ```python
> import calendar
> print(calendar.monthcalendar(2027, 3)[-1])
> ```
> > [!success]- Answer
> > `[29, 30, 31, 0, 0, 0, 0]`. The last week of March 2027 has days from April, shown as `0`.

> [!question]- Q8. What is printed?
> ```python
> import calendar
> c = calendar.Calendar(calendar.SUNDAY)
> print(list(c.itermonthdays2(2027, 2))[:2])
> ```
> > [!success]- Answer
> > `[(0, 6), (1, 0)]`. The week starts on Sunday (weekday 6), which belongs to January, so its day is `0`. Then 1 February is a Monday (weekday 0).

> [!question]- Q9. What is printed?
> ```python
> import calendar
> tc = calendar.TextCalendar()
> print(type(tc.formatmonth(2027, 2)).__name__, isinstance(tc, calendar.Calendar))
> ```
> > [!success]- Answer
> > `str True`. `formatmonth()` returns a string; `TextCalendar` is a subclass of `Calendar`.

> [!question]- Q10. What is printed?
> ```python
> import calendar
> try:
>     calendar.month(2027, 0)
> except IndexError:
>     print('index')
> except ValueError:
>     print('value')
> ```
> > [!success]- Answer
> > `index`. `IllegalMonthError` inherits from **both** `ValueError` and `IndexError`, so the first matching `except` wins.

> [!question]- Q11. What is printed?
> ```python
> import calendar
> c = calendar.Calendar()
> dates = list(c.itermonthdates(2027, 2))
> print(len(dates), calendar.day_name[calendar.weekday(2027, 12, 25)])
> ```
> > [!success]- Answer
> > `28 Saturday`. February 2027 starts on Monday and ends on Sunday, so exactly 4 full weeks; Christmas 2027 is a Saturday.

---

**Related:** [[PCAP - datetime Module]] · [[PCAP - os Module]] · [[Modules and Packages]] · [[Exceptions]]
