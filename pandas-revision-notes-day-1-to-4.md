# Pandas Notes: Day 1 to 4

My own revision notes while learning Pandas. I wrote these in my own words so I can come back and revise quickly. The code is from my practice in Jupyter, using a small made-up employee table (`Name`, `Age`, `city`, `Salary`).

| Day | What I covered |
| --- | --- |
| 1 | DataFrame basics, selecting columns, loc/iloc, filtering, sorting |
| 2 | New columns from calculations, `np.where()`, lambda, `apply()` |
| 3 | `groupby()` and `agg()` |
| 4 | Missing values: `isnull()`, `dropna()`, `fillna()`, `ffill()`, `bfill()` |

Tip to myself: if a column name throws an error, run `table.columns` first. It's usually a spelling or capital letter issue.

---

## Day 1: The basics

**Pandas** lets me work with tables in Python: pick data, filter rows, sort, calculate and clean.

**DataFrame** is just a table. Each row is one record (an employee), each column is a detail (Name, Age, city).

| Index | Name | Age | city |
| --- | --- | --- | --- |
| 0 | Asha | 31 | Delhi |
| 1 | Meera | 30 | Gurugram |
| 2 | Ravi | 32 | Mumbai |

### Selecting columns

```python
table["Name"]             # one column
table[["Name", "city"]]   # two or more columns
```

Mistake I made: for more than one column I need **double** square brackets. The inner brackets make the list.

### loc and iloc

- `loc` picks by **label** (the index name)
- `iloc` picks by **position** (0, 1, 2...)

```python
table.loc[1, "Age"]    # row labelled 1, column Age
table.iloc[1, 1]       # 2nd row, 2nd column
table.loc[1, "Age"] = 31   # change one cell
```

Slicing is different in both. `loc` includes the last label, `iloc` does not:

```python
table.loc[0:2]    # rows 0, 1 and 2
table.iloc[0:2]   # rows 0 and 1
```

Mistake I made: `table.iloc[2]` gives the whole third row, not one cell. To change only one value, give both row and column: `clean_table.loc[2, "Age"] = None`.

### Filtering

```python
table[table["Age"] > 30]
```

Operators: `>`, `<`, `>=`, `<=`, `==`, `!=`

For two conditions:

```python
table[(table["Age"] > 30) & (table["city"] == "Delhi")]   # AND
table[(table["Age"] > 30) | (table["city"] == "Mumbai")]  # OR
```

Mistake I made: use `&` and `|`, not `and` / `or`. And every condition needs its own brackets.

### Sorting

```python
table.sort_values("Age")                    # small to large
table.sort_values("Age", ascending=False)   # large to small
table.sort_values(by=["city", "Age"], ascending=[True, False])
```

With two columns, I need two True/False values, one for each.

---

## Day 2: Calculations and apply()

New column from a calculation:

```python
table["Age_after_7_years"] = table["Age"] + 7
```

**np.where()** works like an if-else for a whole column:

```python
import numpy as np

table["Age_group"] = np.where(table["Age"] >= 31, "31 and Above", "below 31")
```

Format: `np.where(condition, value_if_true, value_if_false)`

**lambda** is a tiny one-line function. `lambda x: x + 7` means "take x, add 7".

**apply()** runs a function on every value of a column:

```python
table["Age"].apply(lambda x: x + 7)
```

This gives the same result as `table["Age"] + 7`. For something this simple the direct way is shorter, but `apply()` is useful when the logic gets bigger.

---

## Day 3: groupby() and agg()

`groupby()` splits the data into groups so I can calculate inside each group.

```python
table.groupby("city")["Age"].mean()
```

How I read it: group by city, take the Age column, find the mean for each city.

Other calculations: `sum()`, `max()`, `min()`, `count()` (count ignores missing values).

```python
table.groupby("city")["Age"].max()
table.groupby("city")["Age"].count()
```

`agg()` lets me do many calculations at once:

```python
table.groupby("city")["Age"].agg(["mean", "max", "min"])
table["Age"].agg(["mean", "sum", "max", "min"])   # works without groupby too
```

Mistake I made: `groupby` needs brackets, like `table.groupby("city")["Age"]`. I also typed `groubby` once. Check the spelling.

---

## Day 4: Missing values

A missing value shows up as `NaN`.

Before experimenting I make a copy so the original stays safe:

```python
clean_table = table.copy()
```

### Finding missing values

```python
clean_table.isnull()          # True where value is missing
clean_table.isnull().sum()    # missing count per column
clean_table.notnull().sum()   # present count per column
```

### dropna(): delete them

```python
clean_table.dropna()            # removes rows with any missing value
clean_table.dropna(axis=1)      # removes columns instead
clean_table.dropna(how="all")   # only if everything in the row is missing
```

Mistake I made: `how="any"` and `how="all"` need quotes, otherwise Python reads `any` as a built-in function and gives an error.

Also, `dropna()` only shows the result. To keep it, save it: `clean_table = clean_table.dropna()`.

### fillna(): replace them

```python
clean_table["Age"].fillna(25)   # only shows, does NOT save

clean_table["Age"] = clean_table["Age"].fillna(25)   # this saves it
```

Fill with average or max:

```python
clean_table["Age"] = clean_table["Age"].fillna(clean_table["Age"].mean())
```

The mean is worked out from the values that exist, and every missing value in that column gets filled.

**Biggest lesson from today:** `fillna()` does not change the table unless I assign it back.

### ffill() and bfill()

- `ffill()` copies the **previous** value down
- `bfill()` copies the **next** value up

```python
clean_table["Age"] = clean_table["Age"].ffill()
clean_table["Age"] = clean_table["Age"].bfill()
```

| Name | Before | After ffill | After bfill |
| --- | --- | --- | --- |
| Asha | 31 | 31 | 31 |
| Meera | NaN | 31 | 32 |
| Ravi | 32 | 32 | 32 |

Why I saw no change at first: I had already filled the missing Age earlier, so there was no NaN left. Always check with `clean_table.isnull().sum()` first.

To practise these properly, make a fresh copy and add missing values on purpose:

```python
practice_table = table.copy()
practice_table.loc[1, "Age"] = None
practice_table.loc[2, "Age"] = None
```

Then try `ffill()` and `bfill()` separately on `practice_table`.
