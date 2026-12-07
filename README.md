<div align="center">

# 🐼 Pandas Cheat Sheet

**A hands-on, run-it-yourself pandas notebook for Data Science, Machine Learning and Deep Learning.**

![Python](https://img.shields.io/badge/Python-3.9%2B-3776AB?logo=python&logoColor=white)
![pandas](https://img.shields.io/badge/pandas-2.2%2B-150458?logo=pandas&logoColor=white)
![Jupyter](https://img.shields.io/badge/Jupyter-Notebook-F37626?logo=jupyter&logoColor=white)
![Sections](https://img.shields.io/badge/sections-27-2ea44f)

[Quick start](#-quick-start) ·
[How to use it](#-how-to-use-this-cheat-sheet) ·
[Section map](#-section-map) ·
[Task → code](#-quick-lookup-task--code) ·
[Gotchas](#-gotchas-read-these-once) ·
[Roadmap](#-roadmap)

</div>

---

## ✨ What is this?

`main.ipynb` is a cheat sheet where **every topic is one short, runnable example** on a tiny DataFrame.
No long theory: you find the section, read 3–5 lines of code, see the output, and copy what you need.

| | |
|---|---|
| 🎯 **Goal** | Quickly remember *how* to do a pandas task |
| 🧪 **Style** | One idea per cell, small data, output always visible |
| 🔁 **Reproducible** | All random data is seeded, so you get the same output as the notebook |
| 📚 **Covers** | 27 sections, from memory usage and `loc/iloc` to `groupby`, `pivot`, `merge` and time series |

---

## 🚀 Quick start

```bash
# 1. clone the repo
git clone <your-repo-url>
cd <your-repo-folder>

# 2. create an isolated environment (recommended)
python -m venv .venv
source .venv/bin/activate        # Windows: .venv\Scripts\activate

# 3. install what the notebook uses
pip install pandas numpy matplotlib seaborn jupyterlab

# optional: only needed for section 23 (automatic profiling report)
pip install ydata-profiling

# 4. open the notebook
jupyter lab main.ipynb
```

> [!NOTE]
> **Minimum versions:** pandas **2.2+** (the notebook uses the `'ME'` / `'YE'` frequency aliases and `DataFrame.map`).
> Check yours in the first cells with `pd.__version__`.

> [!TIP]
> You can also just read it on GitHub: the outputs are saved inside the notebook, so you don't need to run anything to browse it.

---

## 🧭 How to use this cheat sheet

1. **Run the first cells once** (imports + the `generate_random_dataframe` helper). Every section depends on them.
2. **Find your topic** with the [section map](#-section-map) below, then search the notebook for its number, e.g. `# 15)` for groupby.
3. **Copy the code, change the names.** Each section creates its own DataFrame (`df15` belongs to section 15, and so on).
4. **Re-run from the top** if something looks off. A few sections change their DataFrame step by step (for example section 5 drops columns and rows), so running cells out of order gives different results.

### The helper: `generate_random_dataframe`

All the sample data comes from one small function defined near the top of the notebook.

```python
df = generate_random_dataframe(
    shape=(5, 5),                       # (rows, columns)
    scale=10,                           # numbers are random floats in [0, scale)
    seed=1,                             # same seed = same data every run
    str_columns=['a', 'd'],             # these columns become categories instead of numbers
    categories=['A', 'B', 'C'],         # the values those columns can take
)
```

| Argument | Default | Meaning |
|---|---|---|
| `shape` | required | `(n_rows, n_cols)` |
| `scale` | `1.0` | Multiplier for the random numbers |
| `seed` | `42` | Seed of the random generator |
| `columns` | `None` | Custom column names. Default is `a, b, c … z, aa, ab …` |
| `str_columns` | `()` | Which columns hold categorical text |
| `categories` | `("A","B","C")` | Allowed values for the text columns |

It validates its input and raises a clear error for wrong column counts, duplicate names or unknown `str_columns`.

---

## 🗺️ Section map

Sections are grouped here by **what you are trying to do**. The number is the section number in the notebook.

### 1. Load, save and look at data
| # | Section | Key functions | Use it when |
|---|---|---|---|
| 1 | Memory usage | `info(memory_usage="deep")`, `memory_usage()`, `astype` | Your data is big and you need to shrink it |
| 2 | Reading and saving | `to_csv`, `read_csv`, `chunksize` | Moving data in and out, or reading huge files in pieces |
| 25 | First look | `head`, `tail`, `sample`, `shape`, `info`, `describe`, `unique`, `duplicated` | The first 5 minutes with any new dataset |

### 2. Select and filter
| # | Section | Key functions | Use it when |
|---|---|---|---|
| 24 | `loc` and `iloc` | `loc[...]`, `iloc[...]`, boolean masks, lambda selectors | Picking rows and columns by label or by position |
| 5.7 | Filter rows | `isin`, `~` (not) | Keeping or removing rows by a list of values |
| 6 | Query | `query('a == "B"')` | Writing filters as readable strings |
| 11 | Uniques | `unique()` | Seeing which distinct values a column has |
| 12 | Value counts | `value_counts()` | Checking class balance and frequencies |

### 3. Work with columns
| # | Section | Key functions | Use it when |
|---|---|---|---|
| 5 | Columns | `columns`, `add_prefix`, `add_suffix`, `insert`, `drop`, `equals` | Renaming, adding, removing and comparing columns |
| 7 | Split | `str.split(expand=True)` | Turning `"first last"` into two columns |

### 4. Types and conversion
| # | Section | Key functions | Use it when |
|---|---|---|---|
| 8 | Dtypes | `dtypes`, `select_dtypes` | Selecting all numeric or all categorical columns |
| 9 | Convert to number | `astype`, `pd.to_numeric(errors='coerce')`, `fillna` | Text columns that should be numbers |

### 5. Encode categories and bin numbers (feature engineering)
| # | Section | Key functions | Use it when |
|---|---|---|---|
| 3 | Discrete data | `map`, `factorize`, `replace`, `CategoricalDtype(ordered=True)` | Turning labels into numbers for a model |
| 4 | Continuous data | `pd.cut`, `pd.qcut` | Turning numbers into groups (equal-width or equal-size bins) |
| 21 | Map | `Series.map(func)` | Applying your own function to one column |

### 6. Clean data
| # | Section | Key functions | Use it when |
|---|---|---|---|
| 26 | Missing values | `isna`, `notna`, `fillna`, `dropna`, `interpolate` | Any dataset with `NaN` |
| 25.5 | Duplicates | `duplicated()` | Finding repeated rows |

### 7. Combine tables
| # | Section | Key functions | Use it when |
|---|---|---|---|
| 10 | Concat | `pd.concat(ignore_index=True)` | Stacking tables with the same columns |
| 27 | Merge | `merge(how='outer')` | Joining two tables on shared columns |

### 8. Aggregate and reshape
| # | Section | Key functions | Use it when |
|---|---|---|---|
| 15 | Groupby | `groupby`, `agg`, named aggregation, `get_group`, `filter` | "Average of X per group" questions |
| 16 | Pivot | `pivot`, `pivot_table` | Long table → wide table (use `pivot_table` when keys repeat) |
| 17 | Melt | `melt(id_vars, value_vars)` | Wide table → long table |
| 18 | Crosstab | `pd.crosstab`, `normalize`, `sns.heatmap` | Counting how two categories overlap |
| 19 | Stack / unstack | `stack`, `unstack` | Moving between column levels and row levels |
| 13 | Explode | `explode`, then `groupby(level=0).agg(list)` | A cell holds a list and you want one row per item |
| 14 | Diff | `diff`, `pct_change` | Change between neighbouring rows |

### 9. Dates and time
| # | Section | Key functions | Use it when |
|---|---|---|---|
| 20 | Dates | `date_range`, `.dt.strftime`, `.dt.year`, `.dt.is_leap_year` | Building time indexes and reading parts of a date |

### 10. Display and quick EDA
| # | Section | Key functions | Use it when |
|---|---|---|---|
| 22 | Style | `highlight_max`, `background_gradient`, `format`, `bar` | Making a table easier to read in a notebook or a report |
| 23 | Profiling | `ProfileReport` | A full automatic report of a DataFrame in one line |

---

## ⚡ Quick lookup: task → code

Copy-paste versions of the most common tasks. `df` is any DataFrame.

| I want to… | Code | Section |
|---|---|---|
| See the size, types and memory | `df.info(memory_usage="deep")` | 1, 25 |
| Summarize numeric columns | `df.describe()` | 25 |
| Save and read a CSV | `df.to_csv('f.csv', index=False)` · `pd.read_csv('f.csv')` | 2 |
| Read a big file in pieces | `for chunk in pd.read_csv('f.csv', chunksize=10_000): ...` | 2 |
| Select by label / by position | `df.loc[0:3, ['a','b']]` · `df.iloc[0:3, 0:2]` | 24 |
| Keep rows where a value is in a list | `df[df['e'].isin(['A','C'])]` | 5.7 |
| Filter with a readable string | `df.query('a > 5 and e == "B"')` | 6 |
| Select columns by dtype | `df.select_dtypes(include='number')` | 8 |
| Text → numbers (bad values become NaN) | `pd.to_numeric(df['c'], errors='coerce')` | 9 |
| Label → number with your own mapping | `df['a'].map({'A': 1, 'B': 2})` | 3 |
| Label → integer code | `codes, uniques = pd.factorize(df['b'])` | 3 |
| Ordered categories | `df['a'].astype(pd.CategoricalDtype(['A','B','C'], ordered=True))` | 3 |
| Numbers → fixed-width groups | `pd.cut(df['a'], bins=[0, 5, 10], labels=['low', 'high'])` | 4 |
| Numbers → equal-size groups | `pd.qcut(df['a'], q=4)` | 4 |
| Rename all columns | `df.columns = ['x', 'y', 'z']` | 5 |
| Add a column at position 3 | `df.insert(3, 'new', df['a'] / 2)` | 5 |
| Drop a column / rows | `df = df.drop(columns=['a'])` · `df = df.drop(index=[0, 2])` | 5 |
| Split a text column in two | `df[['first', 'last']] = df['name'].str.split(' ', expand=True)` | 7 |
| Count each value | `df['a'].value_counts()` | 12 |
| Count missing values per column | `df.isna().sum()` | 26 |
| Fill or drop missing values | `df.fillna(0)` · `df.dropna()` | 26 |
| Stack two tables vertically | `pd.concat([df1, df2], ignore_index=True)` | 10 |
| Join two tables | `df1.merge(df2, on='name', how='left')` | 27 |
| Average per group | `df.groupby('a')['b'].mean()` | 15 |
| Several stats per group, with clear names | `df.groupby('a').agg(b_mean=('b', 'mean'), b_max=('b', 'max'))` | 15 |
| Table of averages (rows × columns) | `df.pivot_table(index='foo', columns='bar', values='num', aggfunc='mean')` | 16 |
| Wide → long | `df.melt(id_vars=['name'], value_vars=['weight', 'age'])` | 17 |
| Count two categories together | `pd.crosstab(df['Gender'], df['Major'])` | 18 |
| One row per list item | `df.explode('a')` | 13 |
| Change from the previous row | `df['a'].diff()` · `df['a'].pct_change()` | 14 |
| Date range (month end / year end) | `pd.date_range('2026-01-20', freq='2ME', periods=5)` | 20 |
| Read year / weekday of a date | `df['Date'].dt.year` · `df['Date'].dt.dayofweek` | 20 |
| Highlight the maximum in each column | `df.style.highlight_max(color='green')` | 22 |

---

## ⚠️ Gotchas (read these once)

<details>
<summary><b>1. Avoid <code>inplace=True</code></b></summary>

The notebook uses it in section 5 for `drop`, but it is discouraged: it rarely saves memory, and it breaks method chaining.
Prefer `df = df.drop(...)`.
</details>

<details>
<summary><b>2. Do not use <code>float16</code> for real data</b></summary>

`float16` keeps only about 3 significant digits and overflows to `inf` above about 65,504. Use `float32` for machine learning (section 1 and 8 show the conversion).
</details>

<details>
<summary><b>3. <code>map</code> turns unknown keys into <code>NaN</code></b></summary>

In section 3.1 the dictionary must contain **every** label (including `'F'`). A missing key becomes `NaN`, and `NaN > 2` is `False`, so a bug can hide silently.
Check with `df['num_a'].isna().sum()`.
</details>

<details>
<summary><b>4. Date frequency aliases changed</b></summary>

Old `'m'` and `'y'` are removed in new pandas versions. Use `'ME'` (month end) and `'YE'` (year end), as in section 20.
</details>

<details>
<summary><b>5. Pandas 3.0 behaves differently</b></summary>

- **Copy-on-Write is the default:** `df[df.a > 1]['b'] = 0` silently does nothing. Use `df.loc[df.a > 1, 'b'] = 0`.
- Text columns use a dedicated `str` dtype instead of `object`.

The notebook was written for pandas 2.x. If you use 3.x, re-run it and watch for warnings.
</details>

<details>
<summary><b>6. The notebook writes <code>df2.csv</code> next to itself</b></summary>

Section 2 saves a small CSV in the working folder. Add `df2.csv` to your `.gitignore` if you don't want it in the repo.
</details>

---

## 🧱 Conventions used in the notebook

- `dfN` is the DataFrame of **section N** (`df15` → section 15), so you can always find its source.
- Headings follow `# N)` for a section and `## N.M)` for a sub-topic.
- Random data is seeded, so outputs match the saved ones.
- A cell shows **one idea** and ends with its output.

---

## 🛣️ Roadmap

Planned sections, in the order they matter most for ML and DL. Tick them as you add them.

- [x] Selecting data (`loc`, `iloc`)
- [x] First look at a dataset
- [x] Missing values
- [x] Merge
- [ ] Duplicates in depth (`drop_duplicates`, `subset=`)
- [ ] Sorting and ranking (`sort_values`, `nlargest`, `rank`)
- [ ] String methods (`str.lower`, `str.contains`, `str.extract`)
- [ ] `groupby().transform` and window functions (`rolling`, `shift`, `cumsum`)
- [ ] Datetime parsing and `resample`
- [ ] One-hot encoding (`pd.get_dummies`) and scaling
- [ ] Outliers (IQR, `clip`)
- [ ] Correlation and plotting with pandas (`corr`, `hist`, `plot`)
- [ ] Train / validation / test split and data leakage
- [ ] DataFrame → NumPy / PyTorch tensors (`to_numpy`)
- [ ] Parquet and other file formats
- [ ] Method chaining with `.pipe()`

---

## 📚 Learn more

- [pandas User Guide](https://pandas.pydata.org/docs/user_guide/index.html), the official, complete reference
- [pandas API reference](https://pandas.pydata.org/docs/reference/index.html)
- [10 minutes to pandas](https://pandas.pydata.org/docs/user_guide/10min.html), a short official tour
- [Time series offset aliases](https://pandas.pydata.org/docs/user_guide/timeseries.html#offset-aliases) (`ME`, `YE`, `h`, …)
- [Scaling to large datasets](https://pandas.pydata.org/docs/user_guide/scale.html)
- [Python for Data Analysis](https://wesmckinney.com/book/) by Wes McKinney, the book from pandas' creator

---

<div align="center">

Made by **Shane** · If this helped you, give the repo a ⭐

</div>
