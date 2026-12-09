# Data Science Learning Portfolio — Complete Beginner-Friendly Guide, History, Keywords & Notes

![Python](https://img.shields.io/badge/Python-3.12%2B-3776AB?style=for-the-badge&logo=python&logoColor=white)
![NumPy](https://img.shields.io/badge/NumPy-Arrays%20%26%20Math-013243?style=for-the-badge&logo=numpy&logoColor=white)
![Pandas](https://img.shields.io/badge/Pandas-Data%20Analysis-150458?style=for-the-badge&logo=pandas&logoColor=white)
![Matplotlib & Seaborn](https://img.shields.io/badge/Matplotlib%20%2B%20Seaborn-Visualization-11557C?style=for-the-badge)
![Plotly](https://img.shields.io/badge/Plotly-Interactive%20Charts-3F4F75?style=for-the-badge&logo=plotly&logoColor=white)
![SciPy](https://img.shields.io/badge/SciPy-Inferential%20Stats-8CAAE6?style=for-the-badge&logo=scipy&logoColor=white)
![Streamlit](https://img.shields.io/badge/Streamlit-Bank%20Web%20App-FF4B4B?style=for-the-badge&logo=streamlit&logoColor=white)

> **Welcome!** This guide explains **every single folder, file, keyword, history story, and code example** in this repository so clearly that **even a 10–12-year-old or first-time coder** can understand it — while keeping all the real technical details, formulas, and bug notes needed for serious Data Science work.

---

## Table of Contents

- [What Is Data Science? (Explain Like I'm 10)](#what-is-data-science-explain-like-im-10)
- [Learning Roadmap & Repository Map](#learning-roadmap--repository-map)
- [Environment & Quick Start](#environment--quick-start)
- [Module 1: Python Fundamentals, File Handling & OOP Bank Management](#module-1-python-fundamentals-file-handling--oop-bank-management)
  - [What Is Python? & Its History](#what-is-python--its-history)
  - [Python Keywords Explained Simply (Kid-Friendly Dictionary)](#python-keywords-explained-simply-kid-friendly-dictionary)
  - [1.1 Core Python Scripts (`1)Python/`)](#11-core-python-scripts-1python)
  - [1.2 File Handling CRUD Utility (`File-Handling/`)](#12-file-handling-crud-utility-file-handling)
  - [1.3 OOP, JSON, Streamlit & Bank Management (`OOPS Bank Management/`)](#13-oop-json-streamlit--bank-management-oops-bank-management)
- [Module 2: Numerical Computing with NumPy](#module-2-numerical-computing-with-numpy)
  - [What Is NumPy? & Its History](#what-is-numpy--its-history)
  - [NumPy Keywords Explained Simply](#numpy-keywords-explained-simply)
  - [2.1 Array Creation, Attributes & Reductions (`Arrays.ipynb`)](#21-array-creation-attributes--reductions-arraysipynb)
  - [2.2 Indexing, Slicing & Boolean Masks (`Array_indexing.ipynb`)](#22-indexing-slicing--boolean-masks-array_indexingipynb)
  - [2.3 Arithmetic, Broadcasting, Copies & Stacking (`array_operation.ipynb`)](#23-arithmetic-broadcasting-copies--stacking-array_operationipynb)
  - [2.4 NumPy Exercises (`exercise.ipynb`) & Scratch (`Untitled1.ipynb`)](#24-numpy-exercises-exerciseipynb--scratch-untitled1ipynb)
- [Module 3: Data Manipulation & Feature Extraction with Pandas](#module-3-data-manipulation--feature-extraction-with-pandas)
  - [What Is Pandas? & Its History](#what-is-pandas--its-history)
  - [Pandas Keywords Explained Simply](#pandas-keywords-explained-simply)
  - [3.1 Series (`1)series.ipynb`)](#31-series-1seriesipynb)
  - [3.2 DataFrames (`2)dataframes.ipynb`)](#32-dataframes-2dataframesipynb)
  - [3.3 Missing Data (`3)MissingData.ipynb`)](#33-missing-data-3missingdataipynb)
  - [3.4 Merging, Concatenation & Joining (`4)MergingJoining.ipynb`)](#34-merging-concatenation--joining-4mergingjoiningipynb)
  - [3.5 GroupBy & Aggregation (`5)GroupBy.ipynb`)](#35-groupby--aggregation-5groupbyipynb)
  - [3.6 Pivot Tables (`6)PivotTables.ipynb` — Stub + Complete Guide)](#36-pivot-tables-6pivottablesipynb--stub--complete-guide)
  - [3.7 Feature Extraction Project (`8)FeatureExtraction.ipynb` + `anime.csv`)](#37-feature-extraction-project-8featureextractionipynb--animecsv)
  - [3.8 Countries Dataset EDA (`9)Countries.ipynb` + `Countries.csv`)](#38-countries-dataset-eda-9countriesipynb--countriescsv)
- [Module 4: Data Visualization & IPL 2022 Capstone](#module-4-data-visualization--ipl-2022-capstone)
  - [What Is Data Visualization? & Library Histories](#what-is-data-visualization--library-histories)
  - [Visualization Keywords Explained Simply](#visualization-keywords-explained-simply)
  - [4.1 Matplotlib Basics, OOP Figures, Styling & Images (`1)Matplotlib.ipynb`)](#41-matplotlib-basics-oop-figures-styling--images-1matplotlibipynb)
  - [4.2 Distribution Plots (`2)DistributionPlot.ipynb`)](#42-distribution-plots-2distributionplotipynb)
  - [4.3 Categorical Plots (`3)CategoricalPlot.ipynb`)](#43-categorical-plots-3categoricalplotipynb)
  - [4.4 Matrix & Cluster Heatmaps (`4)MatrixPlot.ipynb`)](#44-matrix--cluster-heatmaps-4matrixplotipynb)
  - [4.5 Linear Regression Plots (`5)Regression.ipynb`)](#45-linear-regression-plots-5regressionipynb)
  - [4.6 Interactive Plots with Plotly (`6)Plotly&Cufflinks.ipynb`)](#46-interactive-plots-with-plotly-6plotlycufflinksipynb)
  - [4.7 IPL 2022 Capstone EDA (`7)ipl_project.ipynb` + `IPL.csv`)](#47-ipl-2022-capstone-eda-7ipl_projectipynb--iplcsv)
- [Module 5: Applied Inferential Statistics](#module-5-applied-inferential-statistics)
  - [What Is Statistics? & Its History](#what-is-statistics--its-history)
  - [Statistics Keywords Explained Simply](#statistics-keywords-explained-simply)
  - [5.1 Outlier Detection & Boxplots (`1)boxplot.ipynb`)](#51-outlier-detection--boxplots-1boxplotipynb)
  - [5.2 One-Sample Z-Test (`2)Z-Test.ipynb`)](#52-one-sample-z-test-2z-testipynb)
  - [5.3 One-Sample t-Test (`3)T-test.ipynb`)](#53-one-sample-t-test-3t-testipynb)
  - [5.4 Two-Sample Welch t-Test (`4)Two sample t-test.ipynb`)](#54-two-sample-welch-t-test-4two-sample-t-testipynb)
  - [5.5 Chi-Square Test of Independence (`5)Chi-square.ipynb`)](#55-chi-square-test-of-independence-5chi-squareipynb)
  - [5.6 One-Way ANOVA (`6)Annova_Test.ipynb`)](#56-one-way-anova-6annova_testipynb)
- [Workspace Artifacts, Checkpoints & Stray Files](#workspace-artifacts-checkpoints--stray-files)
- [Known Bugs & Improvement Checklist](#known-bugs--improvement-checklist)

---

## What Is Data Science? (Explain Like I'm 10)

Imagine you run a lemonade stand, and every day you write down the temperature, how many cups you sold, and which flavor kids liked best. After a whole summer, you have a giant messy notebook full of numbers!

**Data Science** is the art of being a **data detective**:
1. **Speak to the computer** (`Python`) so you don't have to do boring math by hand.
2. **Do super-fast number math** (`NumPy`) on thousands of numbers at once.
3. **Clean and organize messy tables** (`Pandas`) like a smart spreadsheet.
4. **Draw colorful pictures and graphs** (`Matplotlib`, `Seaborn`, `Plotly`) so patterns jump right off the page.
5. **Check if a pattern is real or just luck** (`Statistics` + `SciPy`) — like proving *"Yes, hot days really DO sell more lemonade!"*

---

## Learning Roadmap & Repository Map

```mermaid
flowchart LR
    M1["1. Python Core, Files & OOP"] --> M2["2. NumPy Super-Fast Math"]
    M2 --> M3["3. Pandas Clean Tables"]
    M3 --> M4["4. Charts & IPL Project"]
    M4 --> M5["5. Statistics Detective Tests"]
```

| Order | Folder | Contents | What You Learn in Simple Words |
| :---: | :--- | :--- | :--- |
| **1** | [1)Python/](1%29Python/) | 15 `.py` scripts, `File-Handling/`, `OOPS Bank Management/` | Talking to a computer, storing info, fixing errors, saving files, and building a mini bank app! |
| **2** | [2)NumPy/](2%29NumPy/) | 5 `.ipynb` notebooks | Packing numbers into fast grids (`arrays`) and doing math on whole grids in one line. |
| **3** | [3)Pandas/](3%29Pandas/) | 8 `.ipynb` notebooks, `anime.csv`, `Countries.csv` | Reading CSV tables, fixing blanks, gluing tables together, and mining clues from anime & countries data. |
| **4** | [4)MatplotLib+Seaborn/](4%29MatplotLib+Seaborn/) | 7 `.ipynb` notebooks, 3 images, `IPL.csv` | Drawing bar charts, scatter dots, heatmaps, interactive Plotly charts, and analyzing IPL 2022 cricket! |
| **5** | [Stats/](Stats/) | 6 `.ipynb` notebooks | Spotting weird outliers and running hypothesis tests (`Z`, `t`, `Chi-square`, `ANOVA`) to test ideas fairly. |

```text
Data-Science-main/
├── README.md                                  # This complete beginner-friendly guide & reference
├── -tree -r --name-only d34a200               # Stray git show --stat output file from commit d34a200
│
├── 1)Python/
│   ├── 01june.py                              # Convert input strings to int/float/str + dict() example
│   ├── 16march.py                             # Separate positive (>= 0) and negative (< 0) numbers
│   ├── avg.py                                 # Merge two user-input lists and sort ascending
│   ├── dict.py                                # Built-in help(dict) lookup
│   ├── exceptionhandling.py                   # try / except / else / finally division demo
│   ├── inherit.py                             # Multilevel inheritance (Animal -> Dog -> Puppy)
│   ├── jk.py                                  # Convert JSON text into a Python dictionary
│   ├── list.py                                # List indexing, slicing, mutating & searching methods
│   ├── mng_std.py                             # Interactive CLI student marks manager using dict
│   ├── pal.py                                 # Palindrome checker using string slicing [::-1]
│   ├── second.py                              # Find largest and second-largest numbers in a list
│   ├── set.py                                 # Add items to a Python set
│   ├── str.py                                 # String concatenation, methods, validation & slicing
│   ├── sum.py                                 # Old .format(), keyword format, and f-strings
│   ├── tup.py                                 # Split user tuple into even and odd tuples
│   ├── File-Handling/
│   │   └── file_handle.py                     # Interactive CLI file CRUD utility (pathlib + os)
│   └── OOPS Bank Management/
│       ├── app.py                             # Streamlit web UI backed by hello.Bank
│       ├── hello.py                           # Refactored Bank class using JSON persistence
│       ├── main.py                            # Standalone interactive CLI Bank class
│       ├── data.json                          # JSON file holding 3 sample bank accounts
│       └── __pycache__/hello.cpython-312.pyc  # Compiled Python 3.12 bytecode cache
│
├── 2)NumPy/
│   ├── Arrays.ipynb                           # Array creation, random generators, attributes & stats
│   ├── Array_indexing.ipynb                   # 1D/2D indexing, slicing & boolean masking
│   ├── array_operation.ipynb                  # Arithmetic, broadcasting, copy vs view & stacking
│   ├── exercise.ipynb                         # 9x9 Sudoku check & 5x3 student marks matrix exercises
│   ├── Untitled1.ipynb                        # Scratch notebook (print, hello(), pip install numpy)
│   ├── .ipynb_checkpoints/                    # 5 Jupyter checkpoint files
│   └── anaconda_projects/db/project_filebrowser.db
│
├── 3)Pandas/
│   ├── 1)series.ipynb                         # Creating pd.Series from lists, arrays & dicts
│   ├── 2)dataframes.ipynb                     # DataFrames, column/row selection, loc/iloc & filtering
│   ├── 3)MissingData.ipynb                    # Detecting, dropping & filling NaN values
│   ├── 4)MergingJoining.ipynb                 # pd.merge(), pd.concat() & DataFrame.join()
│   ├── 5)GroupBy.ipynb                        # Multi-column groupby() and .agg() statistics
│   ├── 6)PivotTables.ipynb                    # Stub notebook containing pd.pivot_table()
│   ├── 8)FeatureExtraction.ipynb              # Parsing episode counts & airing months from anime.csv
│   ├── 9)Countries.ipynb                      # Exploratory queries on 194-country dataset
│   ├── anime.csv                              # Top 50 anime titles with raw metadata strings
│   ├── Countries.csv                          # 194 countries x 64 economic, social & geo indicators
│   ├── .ipynb_checkpoints/                    # 8 Jupyter checkpoint files
│   └── anaconda_projects/db/project_filebrowser.db
│
├── 4)MatplotLib+Seaborn/
│   ├── 1)Matplotlib.ipynb                     # Pyplot, OO axes, plot types, styling & image cropping
│   ├── 2)DistributionPlot.ipynb               # histplot, jointplot, pairplot & rugplot on 'tips'
│   ├── 3)CategoricalPlot.ipynb                # countplot, barplot, boxplot, violin, strip & swarm
│   ├── 4)MatrixPlot.ipynb                     # Correlation heatmap, clustermap & flights pivot heatmap
│   ├── 5)Regression.ipynb                     # Seaborn lmplot with hue & custom markers
│   ├── 6)Plotly&Cufflinks.ipynb               # Interactive px.line, px.bar, go.Bar, px.scatter, px.box
│   ├── 7)ipl_project.ipynb                    # IPL 2022 capstone analysis & visualizations
│   ├── IPL.csv                                # 74 IPL 2022 matches x 20 match/player/venue columns
│   ├── basicplot.png                          # Saved y = x^2 plot generated by 1)Matplotlib.ipynb
│   ├── images.jpeg                            # 678x452 portrait image used for NumPy array slicing
│   ├── linesdiff.png                          # Exported multi-line styling showcase from cell 20
│   ├── .ipynb_checkpoints/                    # 9 checkpoint files (7 .ipynb + 2 image backups)
│   └── anaconda_projects/db/project_filebrowser.db
│
└── Stats/
    ├── 1)boxplot.ipynb                        # Manual IQR fences, outlier removal & Plotly boxplots
    ├── 2)Z-Test.ipynb                         # One-sample Z-test with scipy.stats.norm
    ├── 3)T-test.ipynb                         # One-sample t-test with Bessel's correction (ddof=1)
    ├── 4)Two sample t-test.ipynb              # Independent two-sample Welch t-test (equal_var=False)
    ├── 5)Chi-square.ipynb                     # Chi-square independence test (Titanic sex vs survived)
    ├── 6)Annova_Test.ipynb                    # One-way ANOVA (Titanic age across pclass 1, 2, 3)
    ├── .ipynb_checkpoints/                    # 6 Jupyter checkpoint files
    └── anaconda_projects/db/project_filebrowser.db
```

---

## Environment & Quick Start

Before running the code, install the Python tools used across the folders:

```bash
pip install numpy pandas matplotlib seaborn plotly cufflinks scipy streamlit python-dateutil jupyterlab
```

How to run each part:

```bash
# 1. Run a simple Python script
python "1)Python/mng_std.py"

# 2. Run the File-Handling tool (from inside its folder)
cd "1)Python/File-Handling" && python file_handle.py

# 3. Run the Bank CLI app (needs data.json in the same folder)
cd "1)Python/OOPS Bank Management" && python main.py

# 4. Launch the Bank Website (Streamlit)
cd "1)Python/OOPS Bank Management" && streamlit run app.py

# 5. Open JupyterLab to run any .ipynb notebook interactively
jupyter lab
```

> [!IMPORTANT]
> Run `main.py`, `app.py`, `8)FeatureExtraction.ipynb`, `9)Countries.ipynb`, `1)Matplotlib.ipynb`, and `7)ipl_project.ipynb` from inside their own folders because they look for files right next to them (`data.json`, `anime.csv`, `Countries.csv`, `images.jpeg`, `IPL.csv`).

---

## Module 1: Python Fundamentals, File Handling & OOP Bank Management

### What Is Python? & Its History

**What is Python? (Simple Explanation):**
Computers don't understand English naturally — deep down they only understand electrical `1`s and `0`s. **Python** is a translator language designed to look almost like plain English so humans can write instructions (code) quickly without weird symbols cluttering the screen!

**History & Fun Facts:**
- **Who invented it?** **Guido van Rossum**, a Dutch computer programmer.
- **When did it start?** He began writing Python during Christmas break in **December 1989** at CWI (a research center in the Netherlands) as a friendlier successor to a teaching language called **ABC**.
- **First release:** Python **0.9.0** came out on **February 20, 1991** (followed by **1.0** in **January 1994**, **2.0** in **October 2000**, and **3.0** in **December 2008**).
- **Why is it called "Python"? (Not the snake!):** While creating it, Guido was reading scripts from a silly 1970s British comedy TV show called ***Monty Python's Flying Circus***. He wanted a short, mysterious, fun name — so he named it Python! That's why Python tutorials often use jokes like `spam` and `eggs` instead of boring variable names.

---

### Python Keywords Explained Simply (Kid-Friendly Dictionary)

In Python, **keywords** are special reserved words that Python already understands (just like `"STOP"`, `"TURN LEFT"`, or `"GO"` on road signs — you can't use them as your own variable names!). Here is every important keyword and data type used across this repository:

#### A. Storing Things (Data Types)
| Term / Type | Kid-Friendly Analogy | Example in Python |
| :--- | :--- | :--- |
| **Variable** | A labeled jar holding a value (`age = 12`). | `name = "Kush"` |
| `int` (Integer) | Whole numbers with no decimal dot (like counting apples). | `5`, `-45`, `2022` |
| `float` | Numbers with a decimal point (like pizza slices `3.5`). | `9.10`, `3.5` |
| `str` (String) | Words or text wrapped inside quotes `"..."` or `'...'`. | `"Delhi"`, `'Hello'` |
| `bool` (Boolean) | A light switch with only two states: `True` (ON) or `False` (OFF). | `True`, `False` |
| `list` `[ ]` | A backpack with numbered pockets in order — you can add, remove, or swap items anytime (**mutable**). | `["Delhi", "Mumbai"]` |
| `tuple` `( )` | A sealed lunchbox in order — once packed, you **cannot** change what's inside (**immutable**). | `(2, 4, 6)` |
| `set` `{ }` | A magic bag of **unique** marbles — duplicates vanish automatically and order doesn't matter. | `{1, 2, 3, 6}` |
| `dict` `{k: v}` | A real dictionary or phonebook matching a **key** (name) to a **value** (phone number / marks). | `{"John": 25}` |
| `None` | An empty box meaning *"nothing here yet!"* | `return None` |

#### B. Making Choices, Looping & Reusing Code (Python Reserved Keywords)
| Keyword | Plain-English Meaning | Mini Example |
| :--- | :--- | :--- |
| `if` / `elif` / `else` | *"If this is true, do A; else if that is true, do B; otherwise do C."* | `if age >= 18: print("Adult")` |
| `for` ... `in` | *"Walk through every item in this list/range one by one."* | `for city in ["Delhi", "Pune"]:` |
| `while` | *"Keep repeating this as long as the condition stays True."* | `while True:` (menu loop) |
| `break` | *"Emergency exit! Jump out of the loop right now."* | `if choice == 'E': break` |
| `continue` | *"Skip the rest of this turn and jump to the next item in the loop."* | `if same: continue` |
| `def` | *"Define (teach Python) a brand-new mini-machine / function!"* | `def convert(x):` |
| `return` | *"Hand the final answer back out of the function."* | `return int(x)` |
| `lambda` | *"A tiny one-line throwaway function with no name."* | `lambda x: x.split('--')[0]` |
| `class` | *"Create a blueprint/cookie-cutter to build objects (OOP)."* | `class Bank:` |
| `global` | *"Reach outside this function and change the outer variable."* | `global count` |
| `import` / `from` | *"Borrow a ready-made toolbox (library) written by someone else."* | `import json`, `from pathlib import Path` |
| `with` ... `as` | *"Open a file safely and auto-close it when done (even if something crashes!)."* | `with open("data.json") as fs:` |
| `try` / `except` | *"Try doing this risky step; if an error pops up, catch it nicely instead of crashing!"* | `try: 10 / a except Exception:` |
| `finally` | *"Run this cleanup step NO MATTER WHAT happened above."* | `finally: print("Done")` |
| `and` / `or` / `not` | Logic glue: `and` (both must be True), `or` (at least one True), `not` (flip True↔False). | `if age >= 18 and pin_ok:` |

---

### 1.1 Core Python Scripts (`1)Python/`)

Folder: [1)Python/](1%29Python/)

#### 1. Playing with Text & Formatting
- **[sum.py](1%29Python/sum.py) (String Formatting)**: Shows 4 ways to put numbers inside a sentence: `.format("Python")`, `{0}` & `{1}` positional slots, `{c}` & `{d}` named slots, and modern f-strings `f"the sum of {a} and {b} is {sum}"`. *(Tip: avoid naming a variable `sum` because Python already has a built-in `sum()` function!)*
- **[str.py](1%29Python/str.py) (String Superpowers)**: Demonstrates joining (`+`), repeating (`"kush"*3` → `"kushkushkush"`), slicing (`word1[1:4]`), `.upper()`, `.lower()`, `.capitalize()`, `.replace()`, `.split()`, `.strip()`, `.startswith()`, `.endswith()`, `.find()`, `.count()`, `.isalpha()`, `.isdigit()`, `.isalnum()`, and flipping text backwards (`word2[::-1]` → `"jawdrahB"`).
- **[pal.py](1%29Python/pal.py) (Palindrome Checker)**: Checks if a word reads the exact same forwards and backwards (like `"madam"` or `"racecar"`):
  ```python
  str1 = "madam"
  print("Palindrome" if str1 == str1[::-1] else "Not a palindrome")
  # Output: Palindrome
  ```

#### 2. Lists & Number Puzzles
- **[list.py](1%29Python/list.py) (List Methods)**: Creates `city = ["Delhi", "Mumbai", "Chennai", "Kolkata"]`, slices backwards (`[-1:-4:-1]`), adds (`append`, `insert`), edits (`city[2] = "Hyderabad"`), deletes (`remove`, `pop`, `clear`), and sorts (`sort`).
  > [!WARNING]
  > Line 19 of [list.py](1%29Python/list.py#L19) writes `city.find("Delhi")`, which crashes with `AttributeError` because `.find()` only exists for strings — lists use `city.index("Delhi")`.
- **[16march.py](1%29Python/16march.py) (Positive vs. Negative)**: Loops through `[-45, 67, 12, -68, -69, 34]` and prints numbers `>= 0` first (`67, 12, 34`), then numbers `< 0` (`-45, -68, -69`).
- **[avg.py](1%29Python/avg.py) (Merge & Sort Lists)**: Asks the user to type two lists of integers, glues them together (`my_list + my_list2`), and sorts them smallest-to-largest with `.sort()`. *(Note: despite the name `avg.py`, it merges & sorts lists instead of finding an average.)*
- **[second.py](1%29Python/second.py) (Runner-Up Finder)**: Scans `[12, 16, 13, 19, 17]` to find both the biggest (`19`) and second-biggest (`17`) numbers in a single loop.

#### 3. Tuples, Sets & Dictionaries
- **[tup.py](1%29Python/tup.py) (Even/Odd Tuple Splitter)**: Turns typed numbers into a sealed `tuple`, then builds two new tuples: `even_nums` (`num % 2 == 0`) and `odd_nums` (`num % 2 != 0`).
- **[set.py](1%29Python/set.py) (Set Mutation)**: Adds `8` and `0` to `{1, 2, 3, 6}` using `.add()`. *(Note: `.add()` returns `None`, so `b = a.add(8)` puts `None` in `b` while changing `a` directly.)*
- **[dict.py](1%29Python/dict.py) (Dictionary Help)**: Calls Python's built-in `help(dict)` to read documentation on dictionaries.
- **[01june.py](1%29Python/01june.py) (Smart Input Converter)**: Defines `convert(x)` which tries converting text into `int` → `float` → leaves as `str`.
  > [!WARNING]
  > Line 10 (`dict(convert(x) for x in input().split())`) crashes with `TypeError` on converted numbers because `dict()` needs `(key, value)` pairs! Collecting into a list `[convert(x) for x in input().split()]` works cleanly.
- **[mng_std.py](1%29Python/mng_std.py) (Student Marks Manager)**: A mini menu app (`A` Add, `B` Update, `C` Search, `D` Display all, `E` Exit) storing `{student_name: marks}` inside a dictionary inside a `while True:` loop.

#### 4. Safety Nets, Family Trees & JSON
- **[exceptionhandling.py](1%29Python/exceptionhandling.py) (Handling Crashes)**: Divides `10 / a`. If `a` is `0`, `except` catches `division by zero` instead of crashing; `else` runs when division succeeds; `finally` **always** prints `"i will run no matter what"`.
- **[inherit.py](1%29Python/inherit.py) (Multilevel Inheritance)**: Shows a 3-generation OOP family tree: `Animal` (`eat()`) → `Dog` (`bark()`) → `Puppy` (`weep()`). A `Puppy` object can `eat()`, `bark()`, AND `weep()`!
- **[jk.py](1%29Python/jk.py) (Reading JSON)**: Uses `json.loads('{"name": "John", "age": 25}')` to turn a JSON text string into a usable Python dictionary.

---

### 1.2 File Handling CRUD Utility (`File-Handling/`)

File: [file_handle.py](1%29Python/File-Handling/file_handle.py)

**What is CRUD?** Every app that manages files or databases does four basic jobs: **C**reate, **R**ead, **U**pdate, and **D**elete (**CRUD**)!
- Uses Python's `pathlib.Path` (modern way to handle file paths safely on Windows/Mac/Linux) and `os.remove`.
- Menu `1` creates a new file, `2` reads and prints a file, `3` renames (`p.rename`), overwrites (`'w'`), or appends (`'a'`), and `4` deletes a file.
- *Bug note*: Line 74 prints `"an error occured as {err}"` without an `f` in front of the quotes, so `{err}` prints literally instead of the real error message.

---

### 1.3 OOP, JSON, Streamlit & Bank Management (`OOPS Bank Management/`)

Files: [main.py](1%29Python/OOPS%20Bank%20Management/main.py) | [hello.py](1%29Python/OOPS%20Bank%20Management/hello.py) | [app.py](1%29Python/OOPS%20Bank%20Management/app.py) | [data.json](1%29Python/OOPS%20Bank%20Management/data.json)

#### Key Concepts & History Behind This Project
- **What is OOP (Object-Oriented Programming)?** Instead of loose variables everywhere, OOP lets you build a **blueprint (`class`)** — like a `Bank` blueprint — that bundles **data** (accounts, balances) and **actions** (create account, deposit, withdraw, delete) together.
- **What is JSON? & History:** **JSON** (*JavaScript Object Notation*) is a super clean, human-readable text format for saving data (`{"name": "akarsh", "balance": 0}`). **Douglas Crockford** (with Chip Morningstar) specified and popularized JSON in **spring 2001** when they needed a lightweight replacement for clunky XML to send data over the web.
- **What is Streamlit? & History:** **Streamlit** lets Python programmers turn normal Python scripts into interactive websites with buttons, sidebars, and input boxes — without learning HTML, CSS, or JavaScript! Created in **2018** (publicly launched in **October 2019** by Adrien Treuille, Thiago Teixeira, and Amanda Kelly; acquired by Snowflake in 2022).

#### How the Bank System Works

```mermaid
flowchart TD
    UI1["main.py (Terminal Text Menu)"] -->|reads & saves| DB["data.json (Saved Accounts)"]
    UI2["app.py (Streamlit Web App)"] -->|calls Bank methods| Logic["hello.py (Bank Brain)"]
    Logic -->|load_data / save_data| DB
```

Sample saved account in `data.json`:
```json
{
    "name": "harsh patel",
    "age": 24,
    "email": "harsh@gmail.com",
    "pin": 1342,
    "accountNo.": "17eL0k@",
    "balance": 1000
}
```
Every new account gets a randomly shuffled 7-character `accountNo.` made of 3 letters + 3 digits + 1 special character (`!@#$%^&*`), requiring `age >= 18` and a 4-digit PIN.

> [!WARNING]
> **Bugs to Watch Out For in `OOPS Bank Management/`**:
> 1. In [main.py](1%29Python/OOPS%20Bank%20Management/main.py#L63), lines 63, 83, 116, and 162 check `if userdata == False:`. Because `userdata` is a list (`[]`), `[] == False` is **never `True`**, so typing a wrong PIN crashes with `IndexError` (`showdetails` also skips checking if `userdata` is empty). Fix: use `if not userdata:`.
> 2. Both `main.py` and `hello.py` don't block negative withdrawal amounts (`amount <= 0`), meaning withdrawing `-500` actually adds money!
> 3. In `app.py` / `hello.py`, converting `int(pin)` loses leading zeros (so `"0123"` becomes `123` → fails 4-digit check), empty PIN fields raise `ValueError`, and `update_user()` skips validating `new_pin` length.

---

## Module 2: Numerical Computing with NumPy

Folder: [2)NumPy/](2%29NumPy/)

### What Is NumPy? & Its History

**What is NumPy? (Simple Explanation):**
Python `list`s are flexible (they can hold a word, a number, and a picture side by side), which makes them slow when doing math on **millions** of numbers. **NumPy** (*Numerical Python*) gives Python super-fast, tightly packed number grids called **arrays (`ndarray`)** where every item has the exact same type — like an organized egg carton made for lightning-fast math!

**History:**
- In **1995**, Jim Hugunin created Python's first fast math library called **Numeric**.
- Around **2001**, **Travis Oliphant** created **Numarray** to fix some Numeric limits.
- In **2005**, **Travis Oliphant** united both communities by combining Numeric and Numarray into one powerhouse library: **NumPy** — today the foundation under Pandas, SciPy, Matplotlib, and almost all AI/ML libraries!

---

### NumPy Keywords Explained Simply

| Keyword / Term | Kid-Friendly Explanation | Example |
| :--- | :--- | :--- |
| `ndarray` (`np.array`) | A super-fast grid of numbers (1D = line, 2D = table/chessboard, 3D = Rubik's cube). | `np.array([1, 2, 3])` |
| `dtype` & Upcasting | Every slot in a NumPy tray must hold the **same type**. Mix `[1, 3.5, "Hi"]` and NumPy converts everything to text (`<U32`)! | `arr.dtype` |
| `shape` & `size` | `shape` = `(rows, columns)`; `size` = total number of boxes (`rows * cols`). | `(3, 3)` → `size = 9` |
| `arange` vs `linspace` | `arange(start, stop, step)` steps by size (`1, 3, 5`); `linspace(start, stop, count)` splits an interval into exact equal pieces! | `np.linspace(1, 10, 5)` |
| `axis=0` vs `axis=1` | `axis=0` runs **vertically down each column**; `axis=1` runs **horizontally across each row**. | `np.sum(arr, axis=0)` |
| `reshape` | Re-folds the exact same numbers into a new rectangle (e.g., 30 numbers → 5 rows × 6 columns). | `arr.reshape(5, 6)` |
| **Boolean Mask** | Asking a True/False question (`arr % 2 == 0`) and keeping only the `True` winners! | `arr[arr % 2 == 0]` |
| **Broadcasting** | Stretching one smaller number automatically across a whole array (`[10, 20] + 10` → `[20, 30]`). | `arr + 10` |
| **Alias vs. `.copy()`** | `c = b` gives two nicknames to the **same** toy (paint `c`, `b` changes too!). `d = b.copy()` makes a **separate clone**. | `d = b.copy()` |
| `vstack` / `hstack` | Gluing arrays like bricks: `vstack` = vertical stack (top/bottom); `hstack` = horizontal stack (side-by-side). | `np.vstack((v1, v2))` |

---

### 2.1 Array Creation, Attributes & Reductions (`Arrays.ipynb`)

Notebook: [Arrays.ipynb](2%29NumPy/Arrays.ipynb) (36 cells)

```python
import numpy as np

# Mixed types automatically upcast to strings (<U32)
arr2 = np.array([1, 2, 3.5, "Hello"])       # array(['1', '2', '3.5', 'Hello'], dtype='<U32')

# Generators
np.arange(1, 11, 2)                         # [1, 3, 5, 7, 9]
np.zeros((3, 4))                            # 3x4 grid of 0.0
np.linspace(1, 10, 5)                       # [1., 3.25, 5.5, 7.75, 10.]

# Random generators
np.random.rand(6)                           # 6 uniform numbers between 0 and 1
np.random.randn(6)                          # 6 bell-curve numbers centered at 0
np.random.randint(10, 20, 10)               # 10 random integers from 10 to 19

# Reductions on [[1,2,3], [4,5,6], [7,8,9]]
arr13.min()                                 # 1
arr13.max()                                 # 9
arr13.sum()                                 # 45
np.sum(arr13, axis=0)                       # [12, 15, 18] (column sums)
np.sum(arr13, axis=1)                       # [6, 15, 24]  (row sums)
arr13.mean(), arr13.std()                   # 5.0, 2.581988...
arr13.argmax(), arr13.argmin()              # flat positions: 8 and 0
```

---

### 2.2 Indexing, Slicing & Boolean Masks (`Array_indexing.ipynb`)

Notebook: [Array_indexing.ipynb](2%29NumPy/Array_indexing.ipynb) (17 cells)

```python
arr = np.arange(1, 31).reshape(6, 5)
arr[1, 2]        # 8  (row 1, col 2)
arr[3:5, 2:4]    # [[18, 19], [23, 24]]
arr[:, 2]        # [3, 8, 13, 18, 23, 28]         (1D list-like shape (6,))
arr[:, 2:3]      # [[3], [8], [13], [18], [23], [28]] (keeps 2D shape (6, 1)!)

# Boolean Masking: keep only even numbers
arr1d = np.arange(1, 31)
evens = arr1d[arr1d % 2 == 0]               # [2, 4, 6, ..., 30]
```

> [!TIP]
> Notice the subtle trick: `arr[:, 2:3]` keeps the answer as a 2D column `(6, 1)` instead of flattening it into 1D `(6,)`!

---

### 2.3 Arithmetic, Broadcasting, Copies & Stacking (`array_operation.ipynb`)

Notebook: [array_operation.ipynb](2%29NumPy/array_operation.ipynb) (31 cells)

- **Element-by-element math**: `+`, `-`, `*`, `/`, `//`, `**` work slot-by-slot without needing `for` loops!
- **Broadcasting**: `np.array([10, 20, 30, 40]) + 10` adds `10` to every single slot → `[20, 30, 40, 50]`.
- **Copying vs. Aliasing**:
  - `c = b; c[0] = 34` changes `b[0]` to `34` too (they share the exact same memory!).
  - `d = b.copy(); d[0] = 34` leaves `b` untouched!
  > [!NOTE]
  > In [array_operation.ipynb](2%29NumPy/array_operation.ipynb), the markdown headings in cells 10, 14, and 18 accidentally swapped the names: `c = b` (aliasing) is labeled `DEEP COPY`, while `b.copy()` is labeled `shallow copy`.
- **Stacking**: `vstack` (top/bottom), `hstack` (side-by-side), `column_stack` (columns side-by-side), and `row_stack` (works like `vstack`, though deprecated in NumPy 2.x).

---

### 2.4 NumPy Exercises (`exercise.ipynb`) & Scratch (`Untitled1.ipynb`)

Notebooks: [exercise.ipynb](2%29NumPy/exercise.ipynb) (18 cells) | [Untitled1.ipynb](2%29NumPy/Untitled1.ipynb) (5 cells)

1. **9×9 Sudoku Checker (`exercise.ipynb` Cells 1–5)**: Checks whether every row (`axis=1`) and column (`axis=0`) adds up to `45` and loops over 3×3 blocks.
   > [!WARNING]
   > Cells 3–5 have a logic bug: the loop overwrites `n` every time so `d = n.sum()` only checks the **bottom-right** 3×3 block, and `(a and b and d) == 45` only prints `True` via Python short-circuiting (`True and True and 45` → `45 == 45`). Also check each block actually contains digits `1..9` without repeats!
2. **Student Marks Matrix (`exercise.ipynb` Cells 6–16)**: Columns `[Age, Math, Science]` for 5 students:
   - Average age: `18.4`
   - Students with Math `> 90`: `[[19, 92, 88]]`
   - Give `+5` bonus marks to Math (`data[:, 1] += 5`) → subject averages become `[86.6, 83.2]`
   - Students scoring $\ge 80$ in both (`(data[:, 1:] > 79).all(axis=1)`): 3 students
   - Replace Science `< 75` with `0`: `data[:, 2][data[:, 2] < 75] = 0`
   - *Bug in Cell 10*: `#find highest science marrks` runs `np.max(data[:])` (max across ALL columns, returning `95` by coincidence) instead of `np.max(data[:, 2])`.
3. **Scratch (`Untitled1.ipynb`)**: Quick test file running `print("Hii")`, `hello()`, and `pip install numpy`.

---

## Module 3: Data Manipulation & Feature Extraction with Pandas

Folder: [3)Pandas/](3%29Pandas/) *(Note: Notebook numbering skips `7)`, jumping from `6)` to `8)`.)*

### What Is Pandas? & Its History

**What is Pandas? (Simple Explanation):**
If NumPy is a box of numbers, **Pandas** is like **Microsoft Excel or Google Sheets controlled by Python code**! It gives every column a name (like `"Age"`, `"Salary"`) and every row a label, and lets you clean messy data, fill in blanks, filter rows, and glue tables together in seconds.

**History (Not named after the bear!):**
- In **2008**, **Wes McKinney** was working as a quantitative financial researcher at AQR Capital Management and was frustrated that Python had no easy way to analyze financial spreadsheets and time-series tables.
- He built **Pandas** — named from **Pan**el **Da**ta (an economics term for multi-dimensional tables) + **P**ython **Da**ta **An**alysis — and convinced his company to release it free and open-source in **2009**.

---

### Pandas Keywords Explained Simply

| Keyword / Method | Kid-Friendly Explanation | Example |
| :--- | :--- | :--- |
| `Series` | **One single labeled column** (like a shopping list with prices). | `pd.Series([10, 20], index=['a','b'])` |
| `DataFrame` | **A whole spreadsheet table** made of rows and named columns. | `pd.DataFrame(data)` |
| `CSV` | *Comma-Separated Values* — a super simple text spreadsheet where commas separate columns. | `pd.read_csv('anime.csv')` |
| `loc` vs `iloc` | `loc` finds rows by their **label name**; `iloc` finds rows by their **counting number** (`0, 1, 2...`). | `df.loc[0]`, `df.iloc[[1, 2]]` |
| `axis=0` / `axis=1` | `axis=0` = rows (vertical); `axis=1` = columns (horizontal). | `df.drop('col', axis=1)` |
| `inplace=True` | *"Edit the real table permanently instead of handing me a temporary preview copy!"* | `df.drop(..., inplace=True)` |
| `NaN` / `isna()` | *Not a Number* — a blank puzzle piece! `isna()` spots blanks; `dropna()` deletes blank rows; `fillna()` fills them in. | `df.fillna(df.mean())` |
| `merge` / `concat` / `join` | `merge` matches rows using a shared column (like matching student IDs); `concat` stacks tables end-to-end; `join` matches by row index. | `pd.merge(emp, sal, on='id')` |
| `groupby` & `agg` | Put rows into buckets (like sorting Lego bricks by color), then count/sum/average each bucket! | `df.groupby('Store')['Sales'].sum()` |
| `pivot_table` | Flip and summarize a long messy log into a clean 2D grid (rows = Categories, cols = Stores). | `pd.pivot_table(...)` |
| **Feature Extraction** | Digging useful hidden numbers (like `"64 eps"` or `"16 months"`) out of messy text paragraphs! | `df['Title'].apply(func)` |

---

### 3.1 Series (`1)series.ipynb`)

Notebook: [1)series.ipynb](3%29Pandas/1%29series.ipynb) (9 cells)

Builds a 1D labeled `pd.Series` from a Python list, a NumPy array, custom `labels = ['a', 'b', 'c']`, or a dictionary `{'a': 10, 'b': 20, 'c': 30}`.

---

### 3.2 DataFrames (`2)dataframes.ipynb`)

Notebook: [2)dataframes.ipynb](3%29Pandas/2%29dataframes.ipynb) (36 cells)

Using a 4-person table (`John`, `Anna`, `Peter`, `Linda` with `Age`, `City`, `Salary`):
- `df["Name"]` gives a 1D `Series`; `df[["Name", "City"]]` gives a 2D `DataFrame`.
- `df2.drop('Designation', axis=1, inplace=True)` permanently removes a column.
- `df2[(df2["Age"] > 30) & (df2["City"] == "Paris")]` filters rows matching multiple rules (always wrap each rule in `(...)`!).

---

### 3.3 Missing Data (`3)MissingData.ipynb`)

Notebook: [3)MissingData.ipynb](3%29Pandas/3%29MissingData.ipynb) (23 cells)

| Task | Method | What Happens in Notebook |
| :--- | :--- | :--- |
| Find `NaN` blanks | `df.isna()` / `df.isna().sum()` | Counts missing cells: `A: 1, B: 0, C: 2, D: 3` |
| Delete any incomplete row | `df.dropna()` | Keeps only row `0` |
| Keep rows with $\ge 3$ values | `df.dropna(thresh=3)` | Keeps rows `0, 1, 4` |
| Fill blanks with numbers / averages | `df.fillna(value=values)` / `df.fillna(df.mean())` | Fills column-by-column using a dictionary or column means |

---

### 3.4 Merging, Concatenation & Joining (`4)MergingJoining.ipynb`)

Notebook: [4)MergingJoining.ipynb](3%29Pandas/4%29MergingJoining.ipynb) (28 cells)

- **`pd.merge(employees, salaries, on='employee_id', how=...)`**:
  - `inner` (default): only IDs present in **both** tables (`1, 2, 3`)
  - `outer`: **all** IDs from both tables (`1, 2, 3, 4, 5, 6, 7`, filling gaps with `NaN`)
  - `left` / `right`: keep everyone from the left table (or right table) + matches
- **`pd.concat([df1, df2], axis=0/1)`**: Glues tables top-to-bottom (`axis=0`) or left-to-right (`axis=1`).
- **`df1.join(df2)`**: Like `merge`, but matches on row **index** and defaults to `how='left'` instead of `'inner'`.

---

### 3.5 GroupBy & Aggregation (`5)GroupBy.ipynb`)

Notebook: [5)GroupBy.ipynb](3%29Pandas/5%29GroupBy.ipynb) (10 cells)

Groups an 8-row sales log (`Category`, `Store`, `Sales`, `Quantity`, `Date`):
```python
df.groupby('Category')['Sales'].sum()             # A: 570, B: 930
df.groupby(['Category', 'Store'])['Sales'].sum()  # Category + Store breakdown
df['Sales'].agg(['sum', 'mean', 'min', 'max', 'count', 'std', 'median'])
```

---

### 3.6 Pivot Tables (`6)PivotTables.ipynb` — Stub + Complete Guide)

Notebook: [6)PivotTables.ipynb](3%29Pandas/6%29PivotTables.ipynb) (1 cell)

> [!NOTE]
> `6)PivotTables.ipynb` currently has only a 1-line unexecuted stub (`pd.pivot_table()`). (A real working pivot table also appears in [4)MatrixPlot.ipynb](4%29MatplotLib+Seaborn/4%29MatrixPlot.ipynb).)

```python
# Complete working example using the sales table from 5)GroupBy.ipynb:
pd.pivot_table(
    df,
    values='Sales',      # Which number to calculate
    index='Category',    # Rows = Category A, B
    columns='Store',     # Columns = Store S1, S2
    aggfunc='sum',       # Add them up (default is 'mean')
    fill_value=0,        # Replace empty cells with 0
    margins=True         # Add 'All' totals row/column
)
```

---

### 3.7 Feature Extraction Project (`8)FeatureExtraction.ipynb` + `anime.csv`)

Files: [8)FeatureExtraction.ipynb](3%29Pandas/8%29FeatureExtraction.ipynb) (20 cells) | [anime.csv](3%29Pandas/anime.csv)

- **The Puzzle**: `anime.csv` has **50 top anime**, but the `Title` column mashes everything into one messy string like:
  `"Fullmetal Alchemist: BrotherhoodTV (64 eps)Apr 2009 - Jul 20103,218,472 membersManga StoreVolume 1€4.58Preview"`
- **Features Extracted**:
  1. `Episodes` (`int`): Grabs the text inside `(...)` and removes `" eps"`.
  2. `Total Time` (`str`): Grabs the 19-character date span after `)` (e.g., `"Apr 2009 - Jul 2010"`).
  3. `Months` (`int`): Uses `datetime.strptime` + `relativedelta` to count total broadcast months.
- **Answers Found**:
  - **Highest Score**: *Fullmetal Alchemist: Brotherhood* (`9.10`)
  - **Most Episodes**: *Gintama* (`201` eps, `48` months)
  - **Longest Running by Months**: *Ginga Eiyuu Densetsu* (`Jan 1988 - Mar 1997` = **`111` months**, 110 eps). *(Note: Cell 16 in the notebook asks for longest running using `df['Episodes'].idxmax()`, which returns `Gintama` by episodes rather than `Months`.)*

---

### 3.8 Countries Dataset EDA (`9)Countries.ipynb` + `Countries.csv`)

Files: [9)Countries.ipynb](3%29Pandas/9%29Countries.ipynb) (20 cells) | [Countries.csv](3%29Pandas/Countries.csv)

Explores **194 countries × 64 columns** (population, GDP, CO2 emissions, internet %, democracy scores, leaders, etc.):
- **Most populated**: `India` (capital `New Delhi`); **2nd most populated leader**: `Xi Jinping` (`China`).
- **Least populated**: `Tuvalu` (capital `Funafuti`).
- **Top 5 Democracy Scores**: `Norway` (`9.87`), `Iceland` (`9.58`), `Sweden` (`9.39`), `New Zealand` (`9.26`), `Denmark` (`9.22`).
- **Regions**: `22` unique regions; `10` countries in `Eastern Europe`; `Nigeria` is Africa's most populated country.
- **Data Checks**: `7` countries have missing `political_leader` values (`Cabo Verde`, `Slovak Republic`, `St. Kitts and Nevis`, `St. Lucia`, `St. Vincent and the Grenadines`, `Timor-Leste`, `West Bank and Gaza`), and `125` countries contain `"republic"` in `country_long`.

---

## Module 4: Data Visualization & IPL 2022 Capstone

Folder: [4)MatplotLib+Seaborn/](4%29MatplotLib+Seaborn/)

### What Is Data Visualization? & Library Histories

**What is Data Visualization? (Simple Explanation):**
Reading 1,000 rows of numbers makes your eyes tired. Turning those numbers into a **bar chart, line graph, or color-coded map** lets your brain spot trends, winners, and weird spikes in **half a second**!

**The Three Visualization Libraries & Their Stories:**
1. **Matplotlib (2003 — John D. Hunter):** Neurobiologist **John D. Hunter** needed to graph brain-wave (ECoG) data for epilepsy patients in Python without paying for expensive MATLAB licenses, so he built Matplotlib to feel just like MATLAB's plotting commands. (Matplotlib charts have since helped image black holes and land Mars rovers!)
2. **Seaborn (2012 — Michael Waskom):** Neuroscience researcher **Michael Waskom** built Seaborn on top of Matplotlib to make pretty statistical charts with one line of code. **Fun fact:** Why do we write `import seaborn as sns`? Because it's named after fictional White House character **S**amuel **N**orman **S**eaborn (`sns`) from the TV show *The West Wing*!
3. **Plotly (2013 — Alex Johnson, Jack Parmer, Chris Parmer & Matthew Sundquist):** Built so charts on web browsers aren't frozen static pictures — you can hover your mouse to see exact numbers, zoom in, and toggle categories interactively!

---

### Visualization Keywords Explained Simply

| Term / Plot | Kid-Friendly Explanation |
| :--- | :--- |
| `Figure` vs `Axes` | `Figure` = the entire sheet of poster paper; `Axes` = one individual chart box drawn on that paper. |
| `subplot` | Splitting one poster paper into a comic-book grid of smaller charts (`plt.subplot(2, 2, 1)`). |
| `dpi` | *Dots Per Inch* — how crisp and high-resolution the image is. |
| **Line Plot** | Connects points over a sequence/time (like tracking your height every birthday). |
| **Scatter Plot** | Dots scattered on X and Y axes to see if two things are related (like bill size vs. tip size!). |
| **Histogram (`histplot`)** | Groups numbers into buckets (like ages `0–10`, `11–20`, `21–30`) and stacks bars to show how common each bucket is. |
| **KDE** | *Kernel Density Estimate* — a smooth wavy hill drawn over a histogram showing where data clusters most. |
| **`jointplot` / `pairplot`** | `jointplot` pairs one X-Y chart with side histograms; `pairplot` draws a full grid comparing *every* pair of numeric columns! |
| **`countplot` vs `barplot`** | `countplot` counts how many rows belong to each category; `barplot` calculates a number (like average or sum) per category. |
| **`boxplot` & `violinplot`** | `boxplot` shows the middle 50% box and outliers; `violinplot` adds curvy density wings on both sides so it looks like a violin! |
| **`stripplot` vs `swarmplot`** | Both show every single dot per category, but `swarmplot` nudges dots sideways so none overlap (like kids lining up neatly!). |
| **Heatmap (`heatmap`)** | A color-coded number grid where bigger/stronger numbers glow hotter or brighter! |
| **Regression (`lmplot`)** | Draws a straight "best-fit" trend line through scattered dots to predict one value from another. |

---

### 4.1 Matplotlib Basics, OOP Figures, Styling & Images (`1)Matplotlib.ipynb`)

Files: [1)Matplotlib.ipynb](4%29MatplotLib+Seaborn/1%29Matplotlib.ipynb) (22 cells) | [basicplot.png](4%29MatplotLib+Seaborn/basicplot.png) | [images.jpeg](4%29MatplotLib+Seaborn/images.jpeg) | [linesdiff.png](4%29MatplotLib+Seaborn/linesdiff.png)

- Plots $y = x^2$ (`plt.plot`), 2×2 subplots (`plt.subplot`), OO figures with inset axes (`fig.add_axes`), scatter/hist/boxplots, and exports `basicplot.png`.
- Loads `images.jpeg` (`shape = (678, 452, 3)` — height × width × RGB color channels!) and crops a slice with `img[210:250, 150:320]` (proving images are just 3D NumPy arrays!).
- Showcases `color`, `lw` (linewidth), `ls` (linestyle), custom dashes (`set_dashes`), and custom markers (`marker`, `markersize`, `markerfacecolor`, `markeredgewidth`, `markeredgecolor`) saved in `linesdiff.png`.

| Saved `basicplot.png` ($y = x^2$) | Styled Lines & Markers (`linesdiff.png`) |
| :---: | :---: |
| ![Basic Quadratic Plot](4%29MatplotLib+Seaborn/basicplot.png) | ![Matplotlib Line and Marker Styling](4%29MatplotLib+Seaborn/linesdiff.png) |

---

### 4.2 Distribution Plots (`2)DistributionPlot.ipynb`)

Notebook: [2)DistributionPlot.ipynb](4%29MatplotLib+Seaborn/2%29DistributionPlot.ipynb) (18 cells)

Uses Seaborn's restaurant `tips` dataset (`244 rows × 7 columns`):
- `sns.histplot(df['total_bill'], bins=20, kde=True)`
- `sns.jointplot(..., kind=...)` with `'scatter'`, `'kde'`, `'hex'`, and `'reg'`
- `sns.pairplot(df, hue='day', palette='rainbow')`
- `sns.rugplot(df)`

---

### 4.3 Categorical Plots (`3)CategoricalPlot.ipynb`)

Notebook: [3)CategoricalPlot.ipynb](4%29MatplotLib+Seaborn/3%29CategoricalPlot.ipynb) (19 cells)

Explores `countplot`, `barplot(estimator=np.sum)`, `boxplot`, `violinplot`, `stripplot`, `swarmplot`, and a layered `violinplot` + `swarmplot` on `tips`.
> [!NOTE]
> Cell 17 says *"Spread means standard deviation in violinplot and swarmplot"*. Technically, violin plots show median, IQR, and KDE density width, while swarm plots display every raw data point rather than standard deviation directly.

---

### 4.4 Matrix & Cluster Heatmaps (`4)MatrixPlot.ipynb`)

Notebook: [4)MatrixPlot.ipynb](4%29MatplotLib+Seaborn/4%29MatrixPlot.ipynb) (13 cells)

- **`tipscorr.corr()`**: Shows how strongly `total_bill`, `tip`, and `size` move together (`total_bill` & `tip` = `0.6757`), drawn with `sns.heatmap(..., annot=True)` and `sns.clustermap(...)`. *(Note: Cell 6 comment calls it "covariance value", though `.corr()` calculates Pearson correlation.)*
- **`flights` Pivot Heatmap**: Turns 144 monthly passenger rows (`1949–1960`) into a Month × Year grid with `pivot_table` and visualizes seasonal travel peaks via `sns.heatmap(pvtflight)`.

---

### 4.5 Linear Regression Plots (`5)Regression.ipynb`)

Notebook: [5)Regression.ipynb](4%29MatplotLib+Seaborn/5%29Regression.ipynb) (4 cells)

Draws separate trendlines + shaded 95% confidence bands for male (`o`) and female (`v`) restaurant bills vs. tips:
```python
sns.lmplot(x='total_bill', y='tip', data=tips, hue='sex', markers=['o', 'v'], scatter_kws={'s': 50})
```

---

### 4.6 Interactive Plots with Plotly (`6)Plotly&Cufflinks.ipynb`)

Notebook: [6)Plotly&Cufflinks.ipynb](4%29MatplotLib+Seaborn/6%29Plotly&Cufflinks.ipynb) (7 cells)

Builds interactive hover/zoom charts (`px.line`, `px.bar`, `go.Bar`, `px.scatter`, `px.box`) on `tips`.
> [!WARNING]
> Cell 1 calls `sns.load_dataset('tips')`, but `import seaborn as sns` is missing from Cell 0! Add `import seaborn as sns` to Cell 0 before running on a fresh kernel.

---

### 4.7 IPL 2022 Capstone EDA (`7)ipl_project.ipynb` + `IPL.csv`)

Files: [7)ipl_project.ipynb](4%29MatplotLib+Seaborn/7%29ipl_project.ipynb) (30 cells) | [IPL.csv](4%29MatplotLib+Seaborn/IPL.csv)

Explores **all 74 IPL 2022 cricket matches** (`70 Group`, `3 Playoff`, `1 Final`, `20 columns`, 0 missing values):
- **Most Wins**: `Gujarat` (`12`), `Rajasthan` (`10`), `Banglore` (`9`), `Lucknow` (`9`).
- **Toss Trends**: Teams chose **Field** `59/74` times vs **Bat** `15/74` times; toss winners won the match **`48.65%`** of the time (essentially a coin flip!).
- **Win Type**: Even split — `37` won by `Wickets`, `37` won by `Runs`.
- **Player of the Match Leaders**: `Kuldeep Yadav` (`4`), `Jos Buttler` (`3`).
- **Top Scorer Totals & Records**: `Jos Buttler` (`651` cumulative top-scorer runs); highest single innings score = `Quinton de Kock` (`140`); biggest run-margin win = `Chennai` (`91` runs).
- **5-Wicket Hauls**: `Yuzvendra Chahal` (`5--40`), `Umran Malik` (`5--25`), `Wanindu Hasaranga` (`5--18`), `Jasprit Bumrah` (`5--10`).
- **Venues**: Wankhede (`21`), DY Patil (`20`), Brabourne (`16`), MCA Pune (`13`), Eden Gardens (`2`), Narendra Modi Stadium (`2`).

> [!NOTE]
> `IPL.csv` has minor spelling variations (`K L Rahul` vs `KL Rahul`, `Banglore`, `R Aswin`, `Suruakumar Yadav`, `Shardul Takur`), Cell 0 markdown lists a non-existent `figure` column while skipping `first_ings_wkts`/`second_ings_wkts`, and Cell 16 chart title has `"plauers"`.

---

## Module 5: Applied Inferential Statistics

Folder: [Stats/](Stats/)

### What Is Statistics? & Its History

**What is Statistics? (Simple Explanation):**
Imagine a giant jar containing **10,000 jellybeans**, and you want to know if half are red. Counting all 10,000 would take forever!
- **Descriptive Statistics** summarizes the handful you *actually* counted (like average, middle value, or a boxplot).
- **Inferential Statistics** uses math to make smart, fair conclusions about the **whole giant jar** just from your small handful — and measures how likely it is that your guess was pure luck!

**History Stories Behind These Tests:**
- **Chi-Square Test (1900 — Karl Pearson):** Created to check if differences in categories (like dice rolls or survival groups) happened by chance or followed a real pattern.
- **Student's t-Test (1908 — William Sealy Gosset):** Invented by a chemist at **Guinness Brewery** in Dublin to test small batches of barley and hops! Because Guinness banned workers from publishing research under their real names, Gosset used the secret pen name **"Student"**!
- **ANOVA (1920s / 1925 — Sir Ronald Fisher):** Created to compare crop yields across 3+ different fertilizers at once (formalized in his 1925 book *Statistical Methods for Research Workers*).
- **Boxplots & 1.5×IQR Rule (1977 — John Tukey):** Introduced in *Exploratory Data Analysis* as a fast visual rule to catch extreme numbers ("outliers").
- **SciPy (early 2000s):** Created by **Travis Oliphant**, **Pearu Peterson**, and **Eric Jones** so Python could run all these statistical tests automatically!

---

### Statistics Keywords Explained Simply

| Keyword / Term | Kid-Friendly Explanation |
| :--- | :--- |
| **Population vs. Sample** | **Population** = *everybody* in the school; **Sample** = the 20 students you actually surveyed. |
| **Mean vs. Median** | **Mean** = add everything and share equally; **Median** = line everyone up shortest-to-tallest and pick the kid in the dead middle! |
| **Standard Deviation ($\sigma$ or $s$)** | How scattered the numbers are: small = everyone scored almost the same; big = scores are all over the place! |
| **Quartiles ($Q_1, Q_3$) & IQR** | $Q_1$ = 25% mark; $Q_3$ = 75% mark; **IQR** = width of the middle 50% of numbers. |
| **Outlier** | A weird super-giant or super-tiny number far outside the crowd (like `201` in `[2, 3, ..., 37, 201]`). |
| **Hypothesis ($H_0$ vs. $H_1$)** | **$H_0$ (Null Hypothesis)**: *"Boring default — there is NO real difference, just luck."* **$H_1$ (Alternative)**: *"Something real IS different!"* |
| **p-value** | The probability of seeing results this extreme **if $H_0$ were purely luck**. Easy rhyme: **"If the p is low, the null must go!"** |
| **Alpha ($\alpha = 0.05$)** | Our 5% "surprise cutoff": if `p < 0.05` (less than a 1-in-20 fluke), we reject $H_0$! |
| **Degrees of Freedom ($df$)** | How many numbers are free to vary when the average is fixed (if 3 numbers average 10, two can be anything, the 3rd is locked in → $df = n - 1$). |

---

| Notebook | Test / Method | Sample / Dataset | Statistic & p-value | Decision ($\alpha = 0.05$) |
| :--- | :--- | :--- | :--- | :--- |
| [1)boxplot.ipynb](Stats/1%29boxplot.ipynb) | IQR Outlier Detection | 17 integers (`2`–`201`) | $Q_1=7.0, Q_3=25.0, \text{IQR}=18.0$ | Filters outlier `201` ($> 52.0$) |
| [2)Z-Test.ipynb](Stats/2%29Z-Test.ipynb) | One-Sample Z-Test | $n=10, \mu=170, \sigma=3$ | $Z = 1.3703, \; p = 0.1706$ | Fail to reject $H_0$ |
| [3)T-test.ipynb](Stats/3%29T-test.ipynb) | One-Sample t-Test | $n=10, \mu=170$, $\sigma$ unknown | $t = 1.7782, \; p = 0.1091$ | Fail to reject $H_0$ *(see bug note)* |
| [4)Two sample t-test.ipynb](Stats/4%29Two%20sample%20t-test.ipynb) | Welch Two-Sample t-Test | Group A vs Group B ($n=10$ each) | $t = 5.8296, \; p = 1.61 \times 10^{-5}$ | Reject $H_0$ |
| [5)Chi-square.ipynb](Stats/5%29Chi-square.ipynb) | Chi-Square Independence | Titanic `sex` $\times$ `survived` | $\chi^2 = 260.72, \; df=1, \; p = 1.20 \times 10^{-58}$ | Reject $H_0$ |
| [6)Annova_Test.ipynb](Stats/6%29Annova_Test.ipynb) | One-Way ANOVA | Titanic `age` by `pclass` (1, 2, 3) | $F = 57.44, \; p = 7.49 \times 10^{-24}$ | Reject $H_0$ |

---

### 5.1 Outlier Detection & Boxplots (`1)boxplot.ipynb`)

Notebook: [1)boxplot.ipynb](Stats/1%29boxplot.ipynb) (9 cells)

Finds Tukey's fences on `[2, 3, 4, 6, 7, 8, 9, 12, 13, 16, 17, 23, 25, 27, 34, 37, 201]`:

$$
\text{IQR} = Q_3 - Q_1 = 25.0 - 7.0 = 18.0
$$

$$
\text{Lower Fence} = Q_1 - 1.5 \times \text{IQR} = -20.0, \qquad \text{Upper Fence} = Q_3 + 1.5 \times \text{IQR} = 52.0
$$

Anything outside $[-20.0, 52.0]$ is an outlier — so `201` gets caught and removed, shown with before/after `px.box` charts.

---

### 5.2 One-Sample Z-Test (`2)Z-Test.ipynb`)

Notebook: [2)Z-Test.ipynb](Stats/2%29Z-Test.ipynb) (6 cells)

Use a **Z-test** when you already know the whole population's spread ($\sigma = 3$) and want to check if 10 people's heights average $\mu = 170$:

$$
Z = \frac{\bar{x} - \mu}{\sigma / \sqrt{n}}
$$

```python
z_score = (s_mean - p_mean) / (p_std / np.sqrt(n))   # 1.3703203194063098
p_value = 2 * (1 - norm.cdf(abs(z_score)))           # 0.17058693287143756
```
Since $p = 0.1706 \ge 0.05$ (`17%` chance by luck), we **keep $H_0$**.

---

### 5.3 One-Sample t-Test (`3)T-test.ipynb`)

Notebook: [3)T-test.ipynb](Stats/3%29T-test.ipynb) (5 cells)

Use a **t-test** when the population spread $\sigma$ is **unknown** (the normal real-world case!) and you estimate it using the sample's own spread $s$ (`ddof=1`, $df = n - 1 = 9$):

$$
t = \frac{\bar{x} - \mu}{s / \sqrt{n}}
$$

Observed output: $t = 1.7782$, $p = 0.1091 \ge 0.05$ → **keep $H_0$**.

> [!WARNING]
> **Bug in Cell 3 of `3)T-test.ipynb`**: Cell 2 creates `t_test`, but Cell 3 writes `abs(t_te)` instead of `abs(t_test)`. Running cleanly raises `NameError: name 't_te' is not defined` unless corrected to `t_test`.

---

### 5.4 Two-Sample Welch t-Test (`4)Two sample t-test.ipynb`)

Notebook: [4)Two sample t-test.ipynb](Stats/4%29Two%20sample%20t-test.ipynb) (6 cells)

Compares two different groups (`group_A` vs `group_B`, 10 scores each) without assuming equal spread (`equal_var=False`, called **Welch's t-test**):

```python
t_stats, p_value = stats.ttest_ind(group_A, group_B, equal_var=False)
# t_stats = 5.829604009507161, p_value = 1.610475598965881e-05
```
Since $p \approx 0.0000161 < 0.05$, we **reject $H_0$** — Group A genuinely scored higher than Group B!

---

### 5.5 Chi-Square Test of Independence (`5)Chi-square.ipynb`)

Notebook: [5)Chi-square.ipynb](Stats/5%29Chi-square.ipynb) (7 cells)

Checks whether two category columns (`sex` and `survived` on the Titanic) are connected or totally unrelated:

$$
\chi^2 = \sum \frac{(O - E)^2}{E}
$$

(`O` = Observed counts in reality; `E` = Expected counts if survival were pure luck):
- `female`: `81` died, `233` survived
- `male`: `468` died, `109` survived

Result: $\chi^2 = 260.7170$, $df = 1$, $p = 1.197 \times 10^{-58} < 0.05$ → **reject $H_0$** (gender and Titanic survival were strongly linked).

---

### 5.6 One-Way ANOVA (`6)Annova_Test.ipynb`)

Notebook: [6)Annova_Test.ipynb](Stats/6%29Annova_Test.ipynb) (11 cells)

Instead of running three separate t-tests (which increases false-alarm risk!), **ANOVA** (*Analysis of Variance*) compares **3 or more groups at once** — here checking if average Titanic passenger `age` differed across 1st, 2nd, and 3rd class (`pclass = 1, 2, 3`) after `.dropna()`:
- $F = 57.4435$, $p = 7.488 \times 10^{-24} < 0.05$ → **reject $H_0$** (at least one ticket class had a significantly different average age).

---

## Workspace Artifacts, Checkpoints & Stray Files

1. **[-tree -r --name-only d34a200](-tree%20-r%20--name-only%20d34a200)**: Stray text file created by an accidental shell redirection of `git show --stat` for commit `d34a200`. Safe to delete.
2. **`.ipynb_checkpoints/` folders** (28 files across `2)NumPy`, `3)Pandas`, `4)MatplotLib+Seaborn`, `Stats`): Auto-created backup snapshots by Jupyter (13 are empty 72-byte templates, 14 are exact copies, 1 differs by 4 blank newlines).
3. **`anaconda_projects/db/project_filebrowser.db`** (4 SQLite files): Empty Anaconda Navigator file-browser databases (`projects` table has 0 rows).
4. **[1)Python/OOPS Bank Management/__pycache__/](1%29Python/OOPS%20Bank%20Management/__pycache__/)**: Python 3.12 compiled bytecode cache for `hello.py`.

---

## Known Bugs & Improvement Checklist

| File | Issue | Suggested Fix |
| :--- | :--- | :--- |
| [1)Python/list.py](1%29Python/list.py#L19) | `city.find("Delhi")` raises `AttributeError` | Replace `.find("Delhi")` with `.index("Delhi")` |
| [1)Python/01june.py](1%29Python/01june.py#L10) | `dict(convert(x) ...)` fails on scalar items | Collect into a `list` or parse `key:value` pairs |
| [1)Python/File-Handling/file_handle.py](1%29Python/File-Handling/file_handle.py#L74) | `"an error occured as {err}"` missing `f` prefix | Change to `f"an error occurred as {err}"` |
| [1)Python/OOPS Bank Management/main.py](1%29Python/OOPS%20Bank%20Management/main.py#L63) | `if userdata == False:` never triggers `True` (`IndexError`); allows negative withdrawals | Use `if not userdata:` and check `amount > 0` |
| [1)Python/OOPS Bank Management/hello.py](1%29Python/OOPS%20Bank%20Management/hello.py#L69) | `withdraw()` accepts `amount <= 0`; `int(pin)` strips leading zeros; `update_user()` skips PIN length check | Enforce `amount > 0` and keep PIN validation on 4-digit strings |
| [1)Python/OOPS Bank Management/app.py](1%29Python/OOPS%20Bank%20Management/app.py#L32) | `int(pin)` crashes on empty or non-numeric PINs | Validate `pin.isdigit() and len(pin) == 4` before casting |
| [2)NumPy/array_operation.ipynb](2%29NumPy/array_operation.ipynb) | Swapped `DEEP COPY` / `shallow copy` labels; `np.row_stack` deprecated | Fix labels and replace `np.row_stack` with `np.vstack` |
| [2)NumPy/exercise.ipynb](2%29NumPy/exercise.ipynb) | Sudoku loop overwrites `n` (only checks 1 block); Cell 10 uses `np.max(data[:])` | Validate all nine 3×3 blocks and use `np.max(data[:, 2])` |
| [3)Pandas/6)PivotTables.ipynb](3%29Pandas/6%29PivotTables.ipynb) | Unexecuted 1-cell stub `pd.pivot_table()` | Add sample dataset and working pivot table examples |
| [3)Pandas/8)FeatureExtraction.ipynb](3%29Pandas/8%29FeatureExtraction.ipynb) | Cell 16 checks `Episodes` instead of `Months` for longest-running anime | Add `df.loc[df['Months'].idxmax()]` (*Ginga Eiyuu Densetsu*, 111 mos) |
| [4)MatplotLib+Seaborn/6)Plotly&Cufflinks.ipynb](4%29MatplotLib+Seaborn/6%29Plotly%26Cufflinks.ipynb) | Uses `sns.load_dataset('tips')` without importing `seaborn` | Add `import seaborn as sns` in Cell 0 |
| [Stats/3)T-test.ipynb](Stats/3%29T-test.ipynb) | Cell 3 references undefined variable `t_te` instead of `t_test` | Change `abs(t_te)` to `abs(t_test)` |
