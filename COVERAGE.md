# Term coverage checklist

Every term, function, method, parameter, definition and figure label from each lecture, lab and practice file (slide text, slide images, code screenshots and notebooks), with the question that covers it.
Total: 2012 terms checked, 0 missing.
Question numbers match the batch played with Order = "In order".

## Syllabus: sample test questions, IWS topics and course rules — 19 terms, 22 questions

| Term | Question |
|---|---|
| Open question sample | Q1 |
| One choice sample total_costs | Q2 |
| Multiple choice sample myList | Q4 |
| Invalid conditional comprehension | Q6 |
| Three question types | Q7 |
| Midterm / Endterm weeks | Q8 |
| Grade formula | Q9 |
| Letter scale A- | Q11 |
| FX / F | Q12 |
| Attendance 20% | Q13 |
| Late submission 50% | Q14 |
| IWS topics | Q15 |
| map / sorted / enumerate / zip | Q16 |
| itertools combinations / permutations / chain / groupby | Q17 |
| groupby consecutive | Q18 |
| Prerequisites / postrequisite | Q19 |
| Credits and hours | Q20 |
| Literature | Q21 |
| Final assessment form | Q22 |

## Lecture 1: Intro to data science. Python basics — 107 terms, 102 questions

| Term | Question |
|---|---|
| Definition of data science | Q1 |
| Related fields: data mining, machine learning, big data | Q2 |
| Descriptive Analytics (Business Intelligence) | Q3 |
| Predictive Analytics (Machine Learning) | Q4 |
| Prescriptive Analytics (Decision Science) | Q5 |
| Goal: turn data into data products | Q6 |
| Workflow: data collection | Q8 |
| Workflow: exploration and visualization | Q7 |
| Workflow: experimentation and prediction | Q9 |
| Dashboard tools: Excel, Sheets, Power BI, Tableau, Looker, R Shiny, d3.js | Q10 |
| Venn: hacking skills, math & statistics, substantive expertise | Q11 |
| Venn: machine learning overlap | Q12 |
| Venn: danger zone | Q12 |
| Venn: traditional research | Q12 |
| Databases vs DS: data value precious/cheap, volume | Q15 |
| Databases examples: bank, personnel, census, medical | Q16 |
| DS examples: clicks, GPS, tweets, sensors | Q16 |
| Priorities DB: consistency, error recovery, auditability | Q18 |
| Priorities DS: speed, availability, query richness | Q18 |
| Structured: schema vs text | Q20 |
| ACID | Q21 |
| CAP theorem, eventual consistency | Q22 |
| NoSQL: MongoDB, CouchDB, HBase, Cassandra, Riak, Memcached | Q23 |
| Why Python: easy, ecosystem, integration, community, flexibility, reproducibility | Q24 |
| Reproducibility: Git, Jupyter | Q25 |
| Integration: SQL/NoSQL, APIs, Excel, cloud, R, C/C++, Java | Q26 |
| Top libs: Scrapy (web crawling) | Q27 |
| Top libs: SQLModel | Q27 |
| Top libs: Matplotlib, Seaborn visualisation | Q27 |
| Top libs: TensorFlow, Keras, PyTorch | Q28 |
| NumPy definition | Q31 |
| NumPy foundation for Pandas, SciPy, TensorFlow | Q32 |
| NumPy features: ndarray, vectorized, math functions, C/C++/Fortran | Q33 |
| pandas: Series and DataFrame | Q34 |
| pandas built on NumPy | Q35 |
| pandas features: loading, cleaning, manipulation, analysis, integration | Q36 |
| matplotlib definition | Q37 |
| matplotlib features: plots, customizable, subplots, pandas integration | Q38 |
| scipy.integrate | Q39 |
| scipy.linalg | Q40 |
| scipy.optimize | Q39 |
| scipy.signal | Q39 |
| scipy.sparse | Q40 |
| scipy.special (SPECFUN, gamma) | Q44 |
| scipy.stats | Q41 |
| SciPy example linalg.solve | Q46 |
| SciPy example integrate.quad | Q47 |
| SciPy example optimize.minimize | Q48 |
| SciPy example stats.norm.cdf | Q49 |
| statsmodels definition | Q50 |
| statsmodels: regression, ANOVA, time series AR/ARIMA/VAR, nonparametric | Q51 |
| Tab completion | Q52 |
| Tab completion of list methods | Q53 |
| Introspection (?) | Q54 |
| %quickref | Q55 |
| %magic | Q55 |
| %debug | Q57 |
| %hist | Q56 |
| %pdb | Q56 |
| %paste | Q59 |
| %cpaste | Q60 |
| %reset | Q57 |
| %page | Q55 |
| %run | Q63 |
| %prun (cProfile) | Q57 |
| %time | Q65 |
| %timeit | Q64 |
| %who, %who_ls, %whos | Q66 |
| %xdel | Q58 |
| Whitespace and colon | Q68 |
| Semicolons | Q68 |
| Passing arguments references (no copying) | Q70 |
| Everything is an object | Q71 |
| Binary operators + - * / | Q77 |
| Floor division // | Q72 |
| Power ** | Q72 |
| Bitwise AND & | Q75 |
| Bitwise OR / | Q76 |
| Exclusive OR ^ | Q74 |
| Mutable: lists, dicts, arrays, classes | Q78 |
| Immutable: strings, tuples | Q79 |
| Mutation example a_list[2] = (3, 4) | Q80 |
| Scalar None | Q81 |
| Scalar str | Q82 |
| Scalar bytes | Q83 |
| Scalar float (64-bit, no double) | Q84 |
| Scalar bool | Q74 |
| Scalar int (arbitrary precision) | Q85 |
| Strings: quotes, triple quotes | Q86 |
| Strings immutable | Q70 |
| str function | Q88 |
| Escape character \ | Q87 |
| String concatenation | Q88 |
| None / is None / is not None | Q89 |
| Implicit return None | Q90 |
| if / elif / else | Q91 |
| for loops | Q97 |
| while loop and break | Q92 |
| pass | Q93 |
| range | Q94 |
| Ternary expressions | Q95 |
| Nested ternary grade example | Q96 |
| RU slide: %pwd %ls %cd %who %reset %run %edit | Q66 |
| RU slide: %time vs %%time | Q99 |
| RU slide: %%writefile %%capture %%bash %%html | Q100 |
| RU slide: %matplotlib inline | Q101 |
| RU slide: %history | Q102 |

## Lecture 2: Data structures and sequences — 95 terms, 97 questions

| Term | Question |
|---|---|
| Tuple definition (fixed-length, immutable) | Q1 |
| Tuple from comma-separated values | Q2 |
| Nested tuple | Q2 |
| tuple() conversion | Q3 |
| tuple([4, 0, 2]) | Q4 |
| Tuple indexing tup[0] | Q3 |
| Mutable object inside tuple modified in place | Q5 |
| Tuple has no append (AttributeError) | Q6 |
| Concatenating tuples with + | Q7 |
| Multiplying a tuple | Q8 |
| Only references copied | Q9 |
| Unpacking tuples | Q10 |
| Nested unpacking | Q11 |
| Underscore for ignored values | Q12 |
| Extended unpacking *rest / *middle | Q13 |
| Rest variable | Q14 |
| Swap variables | Q15 |
| Iterating over sequences of tuples | Q17 |
| Tuple methods count and index | Q19 |
| Why tuples: immutability, hashable, performance, semantic record | Q20 |
| List definition and list() | Q22 |
| list() materializes an iterator | Q23 |
| range(10) object | Q24 |
| Accessing elements colors[0], colors[-1], colors[1:] | Q25 |
| append | Q26 |
| insert | Q26 |
| pop | Q27 |
| remove (first occurrence) | Q28 |
| in / not in | Q30 |
| Concatenating lists + | Q31 |
| extend | Q32 |
| sort | Q33 |
| sort(key=len) | Q34 |
| sort(reverse=True) | Q35 |
| bisect.bisect | Q36 |
| bisect.insort | Q37 |
| bisect does not check sortedness | Q39 |
| Slicing seq[1:5] | Q40 |
| Slice assignment seq[3:4] = [6, 3] | Q41 |
| Slicing seq[:5], seq[3:] | Q42 |
| Negative slicing seq[-4:], seq[-6:-2] | Q43 |
| Step slicing seq[::2], seq[::-1] | Q44 |
| enumerate | Q45 |
| enumerate to build mapping | Q46 |
| sorted | Q47 |
| sorted('horse race') | Q48 |
| sorted vs list.sort | Q49 |
| sorted(reverse=True) | Q50 |
| zip | Q51 |
| zip shortest sequence | Q51 |
| enumerate(zip(...)) with format | Q52 |
| Unzipping zip(*pitchers) | Q53 |
| reversed | Q54 |
| reversed is a generator | Q55 |
| List methods table: append, insert, extend, remove, pop, clear, index, count, sort, reverse, copy | Q60 |
| clear() | Q57 |
| index(x[, start[, end]]) | Q59 |
| reverse() | Q61 |
| dict literal and adding a key | Q63 |
| in for dict keys | Q63 |
| del keyword | Q64 |
| pop method of dict | Q65 |
| keys() and values() iterators | Q66 |
| update method | Q67 |
| Creating dicts from sequences dict(zip(...)) | Q68 |
| Default values get(key, default) | Q69 |
| popitem() | Q70 |
| setdefault | Q69 |
| items() | Q72 |
| by_letter grouping example | Q73 |
| defaultdict | Q74 |
| hash() and hashability | Q75 |
| Valid dict key types | Q76 |
| Tuple as dict key | Q77 |
| set() and set literal | Q78 |
| union / | Q79 |
| intersection & | Q79 |
| in-place intersection &= | Q80 |
| issubset / issuperset | Q81 |
| set equality | Q82 |
| set add / remove / pop / clear | Q83 |
| symmetric_difference | Q84 |
| difference | Q84 |
| _update methods | Q86 |
| isdisjoint | Q87 |
| update for sets | Q88 |
| List comprehension syntax | Q89 |
| List comprehension example upper() | Q90 |
| Dict comprehension syntax | Q91 |
| Set comprehension and map(len, ...) | Q92 |
| Dict comprehension loc_mapping | Q93 |
| Set comprehension with condition | Q94 |
| Nested list comprehension (names with two e's) | Q95 |
| Flattening nested comprehension | Q96 |
| List comprehension inside list comprehension | Q97 |

## Lecture 3: Functions and files — 76 terms, 86 questions

| Term | Question |
|---|---|
| def keyword | Q1 |
| my_function with default z=1.5 | Q2 |
| Positional vs keyword arguments | Q5 |
| Keyword arguments must follow positional | Q6 |
| Keyword arguments in any order | Q4 |
| Namespaces: global and local scope | Q8 |
| Local variable destroyed after function (NameError) | Q9 |
| Modifying a global list inside function | Q9 |
| global keyword | Q8 |
| Returning multiple values (tuple) | Q13 |
| Returning a dict | Q15 |
| Functions are objects / clean_strings | Q16 |
| re.sub | Q16 |
| re module | Q18 |
| str.strip / str.title / list of functions clean_ops | Q19 |
| format() | Q21 |
| Format spec {:.2f} | Q22 |
| slice() | Q23 |
| any() and all() | Q25 |
| filter() | Q26 |
| reduce() | Q27 |
| functools | Q27 |
| map() | Q29 |
| lambda / anonymous function | Q32 |
| equiv_anon | Q33 |
| apply_to_list | Q34 |
| sort with key=lambda len(set(...)) | Q35 |
| Currying | Q36 |
| partial | Q37 |
| iter() / dict iterator | Q38 |
| Generator definition | Q39 |
| yield | Q40 |
| squares generator (lazy start) | Q41 |
| Generator expression | Q43 |
| sum/dict with generator expressions | Q44 |
| itertools.groupby | Q45 |
| float('something') ValueError | Q47 |
| float((1, 2)) TypeError | Q48 |
| attempt_float with try/except | Q49 |
| except (TypeError, ValueError) | Q49 |
| finally | Q51 |
| else in try | Q52 |
| Succeeded / Failed example | Q52 |
| AssertionError in ipython_bug.py | Q54 |
| IPython traceback | Q55 |
| open() | Q56 |
| Default mode 'r' | Q57 |
| Iterating lines | Q58 |
| rstrip EOL | Q59 |
| close() | Q60 |
| with statement | Q61 |
| read(10) text vs binary | Q62 |
| tell() | Q63 |
| seek() | Q64 |
| readlines() | Q65 |
| readline() | Q65 |
| write() | Q67 |
| writelines() | Q68 |
| sys.getdefaultencoding | Q69 |
| Mode w | Q70 |
| Mode x | Q71 |
| Mode a | Q72 |
| Mode r+ | Q73 |
| Mode b | Q61 |
| Mode t | Q75 |
| decode('utf8') | Q76 |
| encoding parameter | Q77 |
| os.remove | Q78 |
| %pushd / %popd | Q79 |
| list insert example | Q80 |
| RU notebook: positional and keyword arguments | Q81 |
| Keyword argument order | Q6 |
| _make_gen generator function | Q83 |
| short_function / equiv_anon | Q84 |
| write_to_file try/except/else/finally | Q85 |
| calling_things traceback | Q86 |

## Lecture 4: NumPy basics — 160 terms, 159 questions

| Term | Question |
|---|---|
| Main areas of functionality | Q1 |
| Speed comparison %time array vs list | Q2 |
| 10 to 100 times faster | Q3 |
| ndarray | Q4 |
| data * 10 / data + data | Q5 |
| Homogeneous data | Q6 |
| shape and dtype | Q7 |
| size, ndim | Q8 |
| np.array from list | Q9 |
| Nested sequences to 2D | Q10 |
| np.array function definition | Q11 |
| dtype inference float64/int64 | Q12 |
| zeros, ones | Q13 |
| empty | Q14 |
| empty dims comment | Q15 |
| arange | Q16 |
| eye | Q17 |
| full | Q18 |
| asarray | Q19 |
| *_like functions | Q20 |
| identity | Q21 |
| arange definition | Q22 |
| dtype metadata | Q23 |
| dtype=np.float64 / np.int32 | Q24 |
| int8/uint8, i1/u1 | Q25 |
| int16, int32, int64 types | Q25 |
| float16 | Q26 |
| float32 | Q24 |
| float128 | Q26 |
| complex64/128/256 | Q29 |
| bool ? | Q25 |
| object O | Q30 |
| string_ S | Q31 |
| unicode_ U | Q31 |
| astype | Q33 |
| astype to float64 | Q34 |
| astype float to int truncation | Q36 |
| numeric strings astype(float) | Q37 |
| astype(calibers.dtype) | Q38 |
| empty dtype='u4' | Q39 |
| astype always copies | Q40 |
| string_ truncation caution | Q41 |
| Vectorization | Q42 |
| arr * arr, arr - arr | Q43 |
| 1 / arr | Q44 |
| arr ** 0.5 | Q45 |
| comparison arr2 > arr | Q46 |
| arr @ arr.T | Q47 |
| Basic indexing arr[5], arr[5:8], assignment | Q48 |
| Slices are views | Q50 |
| arr_slice[1] = 12345 | Q49 |
| arr_slice[:] = 64 | Q51 |
| copy() | Q52 |
| 2D indexing arr2d[0][2], arr2d[0, 2] | Q53 |
| arr3d shape and arr3d[0] | Q54 |
| arr3d[0] = 42 and old_values | Q55 |
| arr3d[1, 0] and x = arr3d[1] | Q56 |
| 1D slicing arr[1:6] | Q57 |
| 2D slicing arr2d[:2], arr2d[:2, 1:] | Q58 |
| Boolean indexing names == 'Bob' | Q59 |
| data[names == 'Bob'] | Q60 |
| ~ negation | Q61 |
| mask with / | Q62 |
| & / ~ operators (not and/or) | Q63 |
| data[data < 0] = 0 | Q64 |
| Fancy indexing definition | Q65 |
| arr[[4, 3, 0, 6]] and negative indices | Q66 |
| arr[[1, 5, 7, 2], [0, 3, 1, 2]] | Q67 |
| arr[[1, 5, 7, 2]][:, [0, 3, 1, 2]] | Q68 |
| Fancy indexing copies | Q69 |
| reshape | Q70 |
| arr.T | Q70 |
| Transpose is a view | Q71 |
| transpose((1, 0, 2)) | Q72 |
| swapaxes | Q72 |
| np.dot(arr, arr.T) | Q74 |
| ufunc definition | Q75 |
| np.sqrt / np.exp | Q76 |
| np.maximum | Q77 |
| abs, fabs | Q78 |
| sqrt, square | Q76 |
| rint | Q5 |
| ceil / floor | Q80 |
| sign | Q81 |
| modf | Q78 |
| log, log10, log2, log1p | Q83 |
| isnan, isfinite, isinf | Q84 |
| logical_not | Q85 |
| cos/cosh/sin/sinh/tan/tanh, arc* | Q86 |
| fmax / fmin | Q87 |
| mod | Q73 |
| copysign | Q88 |
| greater, less, equal | Q90 |
| logical_and/or/xor | Q90 |
| add, subtract, multiply, divide, floor_divide, power | Q91 |
| meshgrid | Q93 |
| np.arange(-5, 5, 0.01) | Q94 |
| imshow / colorbar / cmap | Q95 |
| np.where as vectorized ternary | Q96 |
| np.where(cond, xarr, yarr) | Q97 |
| List comprehension drawbacks | Q98 |
| np.where(arr > 0, 2, -2) and (arr > 0, 2, arr) | Q99 |
| mean, np.mean, sum | Q100 |
| axis=1 meaning | Q101 |
| cumsum | Q102 |
| cumsum(axis=0), cumprod(axis=1) | Q103 |
| cumprod 1D | Q104 |
| Zero-length arrays sum 0, mean NaN | Q105 |
| argmin, argmax | Q106 |
| std, var denominator n | Q107 |
| cumprod definition | Q108 |
| (arr > 0).sum() | Q109 |
| any() / all() | Q110 |
| sort 1D | Q112 |
| sort along axis | Q113 |
| np.unique strings & sorted(set()) | Q114 |
| np.unique ints | Q115 |
| in1d | Q116 |
| intersect1d | Q117 |
| union1d | Q117 |
| setdiff1d | Q117 |
| setxor1d | Q117 |
| np.save | Q121 |
| np.load | Q122 |
| np.savez | Q123 |
| arch['a'] | Q124 |
| savez_compressed | Q125 |
| x.dot(y) | Q126 |
| np.dot(x, np.ones(3)), @ | Q127 |
| @ operator | Q128 |
| inv | Q129 |
| qr | Q130 |
| diag | Q21 |
| trace | Q129 |
| det | Q133 |
| eig | Q134 |
| pinv | Q135 |
| svd | Q136 |
| solve | Q137 |
| lstsq | Q130 |
| mat.dot(inv(mat)) identity | Q139 |
| X.T.dot(X) | Q140 |
| np.random.normal(size=(4, 4)) | Q141 |
| normalvariate %timeit comparison | Q142 |
| Pseudorandom definition | Q143 |
| np.random.seed | Q144 |
| RandomState | Q145 |
| default_rng / random() | Q146 |
| shuffle | Q144 |
| permutation | Q147 |
| rand | Q149 |
| randint | Q148 |
| randn | Q149 |
| binomial, normal, beta, chisquare, gamma, uniform | Q152 |
| Random walk pure Python | Q153 |
| Random walk NumPy | Q154 |
| walk.min / walk.max | Q155 |
| Image: axis 0 / axis 1 indexing figure | Q157 |
| Image: axis 0 rows | Q101 |
| RU notebook: arr.sort(0) | Q159 |

## Lecture 5: Getting started with pandas — 138 terms, 136 questions

| Term | Question |
|---|---|
| import pandas as pd | Q1 |
| from pandas import Series, DataFrame | Q2 |
| Series definition | Q3 |
| obj.values / obj.index (RangeIndex) | Q4 |
| Series with custom index | Q5 |
| obj2['a'], obj2['d'] = 6, obj2[['c','a','d']] | Q5 |
| Boolean filter and scalar multiplication | Q6 |
| np.exp(obj2) / index-value link | Q7 |
| Series as fixed-length ordered dict | Q8 |
| 'b' in obj2 | Q9 |
| Series from dict (sdata) | Q10 |
| Series from dict with index (California NaN) | Q10 |
| isnull / notnull | Q12 |
| name and index.name | Q13 |
| Altering index in place | Q14 |
| DataFrame definition | Q15 |
| DataFrame from dict of lists | Q16 |
| head() | Q16 |
| tail() | Q16 |
| columns ordering | Q18 |
| Missing column debt is NaN | Q19 |
| frame2.columns | Q19 |
| Column retrieval dict-like / attribute | Q20 |
| New columns cannot be created with attribute syntax | Q21 |
| loc for rows | Q22 |
| Assigning scalar and np.arange | Q23 |
| Assigning Series realigns | Q24 |
| Length must match | Q25 |
| Boolean column and del | Q26 |
| Nested dict of dicts | Q27 |
| Outer keys columns, inner keys rows | Q28 |
| frame3.T | Q29 |
| Explicit index with nested dict | Q30 |
| index.name / columns.name | Q31 |
| values attribute | Q32 |
| Constructor inputs table: dict of arrays, dict of Series, dict of dicts | Q28 |
| List of dicts | Q33 |
| 2D ndarray / list of lists / MaskedArray | Q35 |
| Structured/record array | Q36 |
| Index objects hold labels and metadata | Q37 |
| Index immutable (TypeError) | Q38 |
| Immutability makes sharing safe | Q39 |
| pd.Index / is labels | Q40 |
| Index.delete | Q41 |
| Index.drop | Q42 |
| difference / intersection / union | Q43 |
| is_monotonic | Q44 |
| isin (Index) | Q45 |
| append (Index) | Q43 |
| is_unique / unique | Q44 |
| reindex definition | Q47 |
| reindex Series | Q48 |
| reindex method='ffill' | Q49 |
| reindex method='bfill' | Q50 |
| reindex columns | Q51 |
| reindex rows of DataFrame | Q52 |
| fill_value | Q53 |
| limit | Q53 |
| tolerance | Q54 |
| level | Q54 |
| copy argument | Q53 |
| drop Series | Q58 |
| drop rows / axis=1 / axis='columns' | Q59 |
| inplace=True | Q60 |
| Series indexing obj['b'], position, list, boolean | Q61 |
| Label slicing inclusive | Q63 |
| Setting with label slice | Q64 |
| DataFrame column selection | Q65 |
| Row slicing and boolean filtering of DataFrame | Q66 |
| data < 5 assignment | Q67 |
| data[1] KeyError | Q68 |
| loc vs iloc | Q69 |
| data.loc['Colorado', ['two', 'three']] | Q70 |
| data.iloc[2, [3, 0, 1]] | Q70 |
| data.iloc[[1, 2], [3, 0, 1]] | Q71 |
| data.loc[:'Utah', 'two'] | Q72 |
| data.iloc[:, :3][data.three > 5] | Q72 |
| df.at | Q73 |
| df.iat | Q73 |
| df[val], df.loc[:, val], df.iloc[:, where] | Q75 |
| get_value / set_value and boolean DataFrame | Q76 |
| Integer indexing pitfall ser[-1] | Q77 |
| Non-integer index ser2 | Q78 |
| Arithmetic and data alignment s1 + s2 | Q79 |
| Union of indexes, NaN | Q80 |
| DataFrame alignment df1 + df2 | Q81 |
| df1 - df2 disjoint columns | Q82 |
| add with fill_value | Q83 |
| rdiv | Q84 |
| Flexible arithmetic methods table | Q85 |
| reindex with fill_value | Q86 |
| Broadcasting arr - arr[0] | Q87 |
| Broadcasting term | Q88 |
| frame - series | Q89 |
| frame + series2 union | Q90 |
| sub(axis='index') | Q91 |
| ufuncs work with pandas (np.abs) | Q93 |
| apply with lambda max-min | Q94 |
| apply axis='columns' | Q94 |
| apply returning Series (min, max) | Q95 |
| applymap / DataFrame.map | Q96 |
| Series.map(format) | Q96 |
| sort_index Series | Q99 |
| sort_index axis=1, ascending=False | Q100 |
| sort_index returns new object | Q101 |
| sort_values with NaN | Q102 |
| Missing values at end | Q11 |
| sort_values(by=...) | Q104 |
| Ranking definition | Q105 |
| rank() average | Q106 |
| rank(method='first') | Q106 |
| 'average' default | Q107 |
| 'min' / 'max' | Q95 |
| 'dense' | Q107 |
| rank(ascending=False, method='max') | Q111 |
| Duplicate labels is_unique | Q112 |
| Duplicate label returns Series | Q113 |
| df.sum() / sum(axis='columns') | Q114 |
| mean(skipna=False) | Q115 |
| skipna option | Q115 |
| axis option | Q117 |
| level option | Q118 |
| idxmax / cumsum | Q119 |
| describe non-numeric | Q120 |
| describe outputs | Q121 |
| idxmin, idxmax | Q122 |
| argmin, argmax | Q123 |
| count, quantile, median, mad, prod, var, std, skew, kurt | Q124 |
| cummin, cummax, cumprod | Q125 |
| diff | Q128 |
| pct_change | Q126 |
| unique | Q129 |
| unique order observed | Q130 |
| value_counts | Q131 |
| value_counts descending | Q110 |
| isin | Q133 |
| get_indexer / match | Q134 |
| pd.value_counts(sort=False) | Q136 |

## Lecture 6: Data loading, storage and file formats — 111 terms, 110 questions

| Term | Question |
|---|---|
| read_csv | Q1 |
| read_table | Q1 |
| read_fwf | Q1 |
| read_clipboard | Q1 |
| read_excel | Q2 |
| read_hdf | Q6 |
| read_html | Q4 |
| read_json | Q4 |
| read_msgpack | Q8 |
| read_pickle | Q6 |
| read_sas | Q5 |
| read_sql | Q11 |
| read_stata | Q5 |
| read_feather | Q3 |
| Option categories: indexing, type inference, datetime parsing, iterating, unclean data | Q14 |
| read_csv ex1.csv | Q15 |
| read_table sep=',' | Q16 |
| header=None | Q17 |
| names= | Q18 |
| index_col='message' | Q19 |
| Hierarchical index from csv_mindex | Q20 |
| index_col list | Q21 |
| sep='\s+' regex | Q22 |
| Fewer column names → first column index | Q24 |
| skiprows | Q25 |
| Missing value sentinels NA / empty | Q27 |
| isnull on result | Q26 |
| na_values dict sentinels | Q28 |
| na_values list/dict | Q29 |
| header argument | Q30 |
| sep / delimiter argument | Q31 |
| names argument | Q32 |
| skiprows argument | Q33 |
| comment argument | Q34 |
| parse_dates | Q35 |
| keep_date_col | Q36 |
| converters | Q37 |
| dayfirst | Q36 |
| date_parser | Q36 |
| nrows | Q47 |
| iterator | Q40 |
| chunksize | Q48 |
| skip_footer | Q33 |
| verbose | Q40 |
| encoding | Q37 |
| squeeze | Q44 |
| thousands | Q14 |
| pd.options.display.max_rows | Q46 |
| TextFileReader | Q48 |
| Aggregating value_counts over chunks | Q49 |
| to_csv default | Q50 |
| to_csv sep='/' | Q51 |
| sys.stdout | Q52 |
| na_rep='NULL' | Q53 |
| index=False, header=False | Q54 |
| columns subset | Q55 |
| Series.to_csv tseries | Q56 |
| csv.reader | Q57 |
| data_dict with zip(*values) | Q58 |
| csv.Dialect subclass | Q59 |
| csv.reader keyword delimiter='/' | Q60 |
| csv.writer / writerow | Q61 |
| Dialect delimiter | Q62 |
| Dialect lineterminator | Q62 |
| Dialect quotechar | Q31 |
| Dialect quoting QUOTE_ALL/MINIMAL/NONNUMERIC/NONE | Q65 |
| Dialect skipinitialspace | Q66 |
| Dialect doublequote | Q63 |
| Dialect escapechar | Q34 |
| JSON definition | Q8 |
| JSON null → None | Q30 |
| json.loads | Q70 |
| json.dumps | Q72 |
| DataFrame from JSON list of dicts | Q71 |
| pd.read_json example.json | Q74 |
| to_json / orient='records' | Q75 |
| lxml / beautifulsoup4 / html5lib | Q76 |
| read_html returns list | Q77 |
| FDIC failed bank list | Q77 |
| XML definition | Q79 |
| lxml.objectify | Q80 |
| root.get / root.text | Q81 |
| Serialization definition | Q82 |
| to_pickle | Q83 |
| Pickle properties | Q84 |
| pd.read_pickle round trip | Q85 |
| HDF5 definition | Q6 |
| HDF5 features | Q87 |
| HDFStore | Q88 |
| put format='table' / select where | Q89 |
| to_hdf / read_hdf where | Q90 |
| xlrd / openpyxl | Q76 |
| ExcelFile | Q92 |
| read_excel sheet_name | Q93 |
| ExcelWriter / to_excel / save | Q88 |
| requests | Q76 |
| resp.json() | Q96 |
| DataFrame of GitHub issues | Q97 |
| sqlite3 | Q76 |
| commit | Q99 |
| executemany | Q100 |
| fetchall / DataFrame from rows | Q101 |
| cursor.description | Q101 |
| SQLAlchemy create_engine | Q103 |
| Format choice: speed, storage size, portability | Q104 |
| CSV properties | Q105 |
| JSON nested structures | Q105 |
| Columnar storage (Spark, Arrow) | Q107 |
| objectify StringIO getroot | Q108 |
| getroot / getchildren | Q109 |
| StringIO file-like | Q110 |

## Lecture 7: Data cleaning and preparation — 103 terms, 101 questions

| Term | Question |
|---|---|
| NaN / NA representation | Q1 |
| isnull on string data, None as NA | Q2 |
| None treated as NA | Q3 |
| dropna (table) | Q4 |
| fillna (table) | Q5 |
| isnull / notnull (table) | Q6 |
| Series dropna / data[data.notnull()] | Q7 |
| DataFrame dropna default and how='all' | Q8 |
| dropna drops any row | Q9 |
| dropna(axis=1, how='all') | Q11 |
| dropna(thresh=...) | Q12 |
| thresh meaning | Q13 |
| fillna(0) and fillna dict | Q14 |
| dict fill per column | Q15 |
| fillna inplace=True | Q16 |
| ffill / limit | Q17 |
| bfill | Q5 |
| fillna(data.mean()) | Q19 |
| fillna value argument | Q20 |
| fillna method argument | Q21 |
| fillna limit argument | Q22 |
| fillna axis argument | Q4 |
| duplicated() | Q23 |
| duplicated definition | Q24 |
| drop_duplicates subset and keep='last' | Q25 |
| keep first default | Q26 |
| map with dict meat_to_animal | Q27 |
| str.lower before map | Q27 |
| map with lambda | Q29 |
| replace single value | Q30 |
| replace list with list | Q31 |
| replace dict | Q31 |
| index.map transform | Q32 |
| rename with functions str.title / str.upper | Q33 |
| rename with dicts (INDIANA, peekaboo) | Q34 |
| rename inplace | Q35 |
| Discretization and binning | Q36 |
| pd.cut ages bins / codes / value_counts | Q37 |
| Interval notation open/closed | Q38 |
| right=False | Q39 |
| labels=group_names | Q40 |
| cut with integer bins and precision | Q41 |
| qcut quartiles | Q42 |
| qcut custom quantiles | Q43 |
| Outliers col[np.abs(col) > 3] | Q44 |
| any(axis=1) rows exceeding 3 | Q44 |
| Capping with np.sign(data) * 3 | Q45 |
| np.sign | Q46 |
| describe for outliers | Q45 |
| take with permutation | Q48 |
| np.random.permutation | Q49 |
| sample(n=3) | Q50 |
| sample with replacement | Q51 |
| get_dummies prefix and join | Q52 |
| get_dummies definition | Q53 |
| MovieLens movies.dat read_table sep='::' | Q54 |
| Genre dummies with get_indexer | Q55 |
| add_prefix('Genre_') | Q55 |
| get_dummies with cut recipe | Q57 |
| split and strip | Q58 |
| '::'.join and concatenation | Q59 |
| index vs find | Q60 |
| in, find, index, count | Q61 |
| replace string | Q62 |
| rfind | Q63 |
| startswith / endswith | Q64 |
| ljust / rjust | Q65 |
| strip / rstrip / lstrip | Q65 |
| lower / upper | Q27 |
| re.split(\s+) | Q67 |
| \s+ meaning | Q68 |
| re.compile | Q69 |
| regex.findall whitespace | Q70 |
| Email regex findall | Q71 |
| re.IGNORECASE | Q69 |
| search with start/end and match None | Q73 |
| match only at beginning | Q74 |
| regex.sub REDACTED | Q75 |
| groups with parentheses | Q76 |
| Group parentheses meaning | Q77 |
| findall with groups -> tuples | Q78 |
| sub with \1 \2 \3 | Q79 |
| findall / finditer / match / search table | Q80 |
| sub / subn | Q81 |
| Vectorized str with NaN, str.contains | Q84 |
| Vectorized methods skip NA | Q85 |
| str[:5] and str.get(1) | Q86 |
| str.findall | Q87 |
| str.extract | Q88 |
| str.cat | Q23 |
| str.repeat | Q50 |
| str.pad / center | Q90 |
| isalnum, isalpha, isdecimal, isdigit, islower, isnumeric, isupper | Q92 |
| str.len | Q93 |
| str.count | Q94 |
| str.slice / get | Q88 |
| str.split | Q96 |
| str.join | Q97 |
| str.match / str.replace / str.strip | Q85 |
| Image: box plot Minimum/Maximum Q1-1.5IQR | Q98 |
| Image: Q1 median Q3 IQR | Q99 |
| IQR outlier rule | Q100 |
| Image: outliers scatter | Q100 |

## Lecture 8: Data wrangling: join, combine, reshape — 78 terms, 80 questions

| Term | Question |
|---|---|
| Hierarchical indexing definition | Q1 |
| Series with MultiIndex, data['b'], data['b':'c'], data.loc[['b','d']] | Q2 |
| Selection from an inner level data.loc[:, 2] | Q3 |
| unstack | Q4 |
| unstack(level=1, fill_value=0) | Q5 |
| stack inverse | Q6 |
| DataFrame with hierarchical index and columns | Q7 |
| Column groups frame['Ohio'] | Q7 |
| index.names / columns.names | Q7 |
| swaplevel | Q10 |
| swaplevel definition | Q11 |
| sort_index(level=1) | Q10 |
| swaplevel(0, 1).sort_index(level=0) | Q13 |
| Summary statistics by level | Q14 |
| sum(level=...) | Q15 |
| set_index | Q16 |
| set_index drop=False | Q17 |
| reset_index | Q18 |
| merge / concat / combine_first overview | Q19 |
| Many-to-one join | Q21 |
| Default keys overlapping columns | Q22 |
| left_on / right_on | Q23 |
| how='outer' result | Q24 |
| 'inner' | Q25 |
| 'left' | Q26 |
| 'outer' | Q27 |
| 'right' | Q28 |
| Many-to-many joins | Q30 |
| merge on multiple keys | Q31 |
| Overlapping column names _x _y | Q31 |
| suffixes | Q32 |
| merge argument on | Q33 |
| merge left_index / right_index | Q34 |
| merge sort | Q35 |
| merge indicator / _merge | Q36 |
| merge copy | Q37 |
| Merging on index right_index=True | Q38 |
| Hierarchical index merge lefth/righth | Q39 |
| left_on list for MultiIndex | Q40 |
| left_index and right_index together | Q41 |
| join method | Q42 |
| join on column | Q43 |
| join list of DataFrames | Q44 |
| np.concatenate | Q45 |
| concat Series | Q46 |
| concat axis | Q47 |
| join='inner' | Q48 |
| keys hierarchical index and unstack | Q49 |
| keys become column headers | Q50 |
| concat DataFrames with keys | Q51 |
| concat dict | Q52 |
| names for levels | Q53 |
| ignore_index | Q54 |
| objs | Q55 |
| verify_integrity | Q56 |
| levels | Q1 |
| join_axes | Q56 |
| join argument | Q59 |
| np.where(pd.isnull(a), b, a) and combine_first | Q60 |
| combine_first DataFrame | Q61 |
| stack / unstack actions | Q62 |
| data.stack and unstack('state') | Q63 |
| innermost level default | Q64 |
| unstack introduces NaN / stack filters | Q66 |
| unstacked level lowest | Q67 |
| macrodata PeriodIndex | Q68 |
| long format ldata | Q69 |
| pivot long to wide | Q70 |
| pivot arguments | Q71 |
| pivot without values | Q72 |
| melt inverse of pivot | Q19 |
| melt with id | Q74 |
| pivot back and reset_index | Q75 |
| melt value_vars | Q76 |
| melt without id_vars | Q77 |
| Image: Table 8-1 join types | Q78 |
| Table 8-1 'output' typo | Q79 |
| how='output' error | Q80 |

## Lecture 9: Plotting and visualization — 94 terms, 94 questions

| Term | Question |
|---|---|
| import matplotlib.pyplot as plt | Q1 |
| %matplotlib inline | Q2 |
| Simple line plot plt.plot(data) | Q3 |
| plot/scatter/bar/hist/imshow list | Q4 |
| plt.figure(figsize) | Q5 |
| add_subplot(2, 2, 1) | Q6 |
| plt.plot draws on last subplot | Q7 |
| ax.hist bins color alpha | Q8 |
| ax.scatter | Q9 |
| plt.subplots(2, 3) axes array | Q10 |
| sharex / sharey | Q11 |
| subplot_kw | Q11 |
| nrows / ncols | Q13 |
| **fig_kw | Q14 |
| subplots_adjust wspace/hspace | Q15 |
| subplots_adjust left/bottom/right/top | Q16 |
| 'g--' style string | Q17 |
| linestyle / color explicit | Q18 |
| 'ko--' markers | Q19 |
| marker='o' explicit | Q20 |
| Linear interpolation | Q21 |
| drawstyle='steps-post' | Q22 |
| legend loc=4 | Q23 |
| xlim / xticks / xticklabels | Q24 |
| Get or set usage of pyplot functions | Q25 |
| set_xticks / set_xticklabels rotation fontsize | Q26 |
| set_xlabel / set_ylabel / set_title | Q27 |
| ax.set(**props) | Q28 |
| Adding legends with label= | Q29 |
| loc='best' | Q30 |
| _nolegend_ | Q31 |
| 'k.' style | Q32 |
| ax.text | Q33 |
| ax.annotate with arrowprops | Q34 |
| spx.asof | Q35 |
| set_xlim / set_ylim zoom | Q36 |
| spx.csv read with parse_dates | Q37 |
| Rectangle / Circle / Polygon | Q38 |
| add_patch | Q39 |
| plt.savefig | Q40 |
| dpi and bbox_inches='tight' | Q41 |
| Format inferred from extension | Q42 |
| dpi argument | Q43 |
| facecolor / edgecolor | Q43 |
| format argument | Q45 |
| fname argument | Q46 |
| BytesIO buffer | Q47 |
| plt.rc figure | Q48 |
| plt.rc font | Q49 |
| pandas plot attribute | Q50 |
| Series.plot line with index on x-axis | Q51 |
| use_index | Q52 |
| DataFrame.plot lines and legend | Q53 |
| plot argument ax | Q54 |
| plot argument style | Q55 |
| plot argument alpha | Q56 |
| plot argument kind values | Q57 |
| logy | Q58 |
| rot | Q26 |
| xticks / yticks / xlim / ylim | Q60 |
| grid | Q5 |
| subplots | Q5 |
| DataFrame plot args sharex figsize title legend sort_columns | Q63 |
| plot.bar with ax color alpha | Q64 |
| plot.barh | Q65 |
| Series index as bar labels | Q51 |
| DataFrame bar groups, Genus legend | Q67 |
| stacked=True | Q68 |
| crosstab tips day size | Q69 |
| div normalize rows | Q70 |
| drop 1- and 6-person parties | Q71 |
| tip_pct column | Q72 |
| sns.barplot confidence interval | Q73 |
| hue | Q74 |
| sns.set(style="whitegrid") | Q75 |
| sns.set(font_scale) | Q76 |
| heatmap / boxplot / violinplot | Q77 |
| Histogram definition | Q78 |
| plot.hist(bins=100) | Q79 |
| plot.density / kde | Q80 |
| sns.distplot bimodal | Q81 |
| log diff trans_data | Q82 |
| sns.regplot | Q83 |
| sns.pairplot diag_kind='kde' | Q84 |
| factorplot / catplot facets | Q85 |
| row='time', col='smoker' | Q86 |
| kind='box' | Q87 |
| Box plot meaning | Q88 |
| Bokeh and Plotly | Q89 |
| RU notebook: sns.histplot | Q90 |
| RU notebook: missing value gap / outlier box | Q91 |
| RU notebook: object-oriented interface | Q92 |
| annotate arrowprops headwidth headlength alignment | Q93 |
| annotate in code | Q94 |

## Lecture 10: Data aggregation and group operations — 73 terms, 74 questions

| Term | Question |
|---|---|
| Group operation tasks | Q1 |
| split-apply-combine | Q2 |
| Grouping key forms (array, column name, dict/Series, function) | Q3 |
| GroupBy object lazy | Q4 |
| grouped.size / mean | Q5 |
| Multiple keys means.unstack | Q6 |
| Arrays as keys (states, years) | Q7 |
| groupby(['key1','key2']).size() | Q8 |
| Nuisance column | Q9 |
| Missing group keys excluded | Q10 |
| Iterating over groups | Q11 |
| Multiple keys tuple in iteration | Q12 |
| dict(list(groupby)) | Q13 |
| groupby axis=0 default | Q14 |
| groupby dtypes axis=1 | Q15 |
| Syntactic sugar column selection | Q16 |
| Series vs DataFrame selection | Q17 |
| Grouping with dict mapping | Q18 |
| Unused keys fine | Q19 |
| Series as mapping | Q20 |
| Grouping with functions len | Q21 |
| Function called on index values | Q22 |
| Mixing functions with arrays | Q23 |
| Grouping by index levels | Q24 |
| hier_df cty count | Q25 |
| Optimized methods count/sum/mean/median/std/var/min/max/prod/first/last | Q26 |
| quantile | Q27 |
| peak_to_peak with agg | Q28 |
| agg / aggregate custom function | Q29 |
| grouped.describe | Q30 |
| tip_pct tip / total_bill | Q31 |
| agg('mean') on tips | Q32 |
| agg list of functions | Q33 |
| agg (name, function) tuples | Q34 |
| agg functions on multiple columns hierarchical | Q35 |
| ftuples Durchschnitt Abweichung | Q36 |
| agg dict | Q37 |
| dict for different functions | Q38 |
| agg dict with lists | Q39 |
| as_index=False | Q40 |
| reset_index alternative | Q41 |
| top function with sort_values | Q42 |
| apply with extra arguments | Q43 |
| apply definition | Q44 |
| describe and unstack('smoker') | Q45 |
| group_keys | Q46 |
| Quantile and bucket analysis with cut and get_stats | Q47 |
| cut categorical to groupby | Q48 |
| qcut labels=False | Q49 |
| fillna with mean | Q50 |
| Group-specific fill with mean | Q51 |
| fill_values with g.name | Q52 |
| g.name | Q53 |
| Card deck example | Q55 |
| deck.groupby(get_suit).apply(draw) | Q55 |
| group_keys=False with draw | Q56 |
| pivot_table default mean | Q57 |
| pivot_table values, index, columns, margins | Q58 |
| margins All | Q59 |
| aggfunc=len | Q60 |
| fill_value=0 | Q62 |
| pivot_table options | Q63 |
| crosstab definition | Q64 |
| crosstab Nationality Handedness | Q65 |
| crosstab with lists | Q66 |
| Image: Figure 10-1 group aggregation | Q67 |
| Image: Figure 10-1 split apply combine | Q67 |
| Image: Table 10-2 dropna | Q69 |
| Image: Table 10-2 defaults | Q70 |
| Image: Table 10-2 values/index/columns/fill_value | Q71 |
| RU notebook: count vs size | Q72 |
| count vs size meaning | Q73 |
| RU notebook: qcut buckets | Q74 |

## Lecture 11: Time series — 100 terms, 103 questions

| Term | Question |
|---|---|
| Time series definition | Q1 |
| datetime module | Q2 |
| time module | Q3 |
| calendar module | Q4 |
| dateutil | Q5 |
| pytz | Q6 |
| arrow | Q7 |
| Timestamps / fixed periods / intervals / elapsed time | Q8 |
| datetime types date, time, datetime, timedelta, tzinfo | Q9 |
| timedelta days seconds | Q10 |
| start + timedelta(12) | Q11 |
| timedelta minutes seconds | Q12 |
| datetime limitations | Q13 |
| pandas Timestamp | Q14 |
| str / strftime | Q15 |
| %Y %y | Q16 |
| %m %d | Q17 |
| %H %I | Q18 |
| %M %S | Q19 |
| %w | Q20 |
| %U %W | Q21 |
| strptime | Q22 |
| strptime definition | Q23 |
| dateutil parse | Q24 |
| dayfirst | Q24 |
| parse advantage | Q25 |
| pd.to_datetime | Q26 |
| NaT | Q27 |
| pd.isnull | Q26 |
| DatetimeIndex | Q28 |
| Alignment ts + ts[::2] | Q28 |
| datetime64 nanosecond | Q30 |
| Timestamp scalar | Q31 |
| Indexing ts['1/10/2011'] / '20110110' | Q32 |
| longer_ts year / month selection | Q33 |
| Slicing by datetime | Q35 |
| Range query not contained | Q36 |
| truncate | Q37 |
| truncate before/after meaning | Q38 |
| W-WED and long_df.loc | Q39 |
| Duplicate indices is_unique | Q40 |
| groupby(level=0) | Q41 |
| date_range | Q43 |
| date_range start/end periods | Q44 |
| date_range default daily | Q45 |
| BM business month end | Q46 |
| normalize | Q47 |
| Frequency B | Q49 |
| Frequency D | Q50 |
| Frequency M MS | Q51 |
| Frequency SM | Q52 |
| Frequency Q QS | Q53 |
| Frequency A Y AS YS | Q54 |
| Frequency H T S | Q55 |
| Frequency L U N | Q56 |
| Frequency BH | Q57 |
| Offset definition | Q58 |
| Hour(4), Hour(2) + Minute(30) | Q59 |
| freq='4h' | Q60 |
| freq='1h30min' | Q61 |
| WOM-3FRI | Q62 |
| Shifting definition | Q64 |
| shift(2) / shift(-2) | Q65 |
| Percent change | Q66 |
| shift with freq | Q68 |
| 90T minutes | Q69 |
| Day / MonthEnd offsets | Q70 |
| rollforward / rollback | Q71 |
| groupby(offset.rollforward) | Q72 |
| pytz.timezone | Q73 |
| all_timezones / common_timezones | Q74 |
| Naive ts.tz None | Q75 |
| Naive datetime definition | Q76 |
| tz='UTC' in date_range | Q77 |
| tz_localize / tz_convert | Q78 |
| tz_localize vs tz_convert | Q79 |
| Timestamp tz_localize / tz_convert / tz param | Q80 |
| UTC nanoseconds since epoch .value | Q81 |
| .value unchanged | Q82 |
| DST | Q83 |
| DST forward Hour() | Q84 |
| DST backward 2 * Hour() | Q85 |
| Different time zones combined -> UTC | Q86 |
| Result UTC | Q86 |
| Period definition (slide) | Q88 |
| Common frequencies D M Q H | Q89 |
| Image: %z %F %D | Q90 |
| Image: strftime %F %D %a %A %b %B %I %p | Q91 |
| Image: Table 11-3 %a %A %b %B | Q92 |
| Image: Table 11-3 %c %p %x %X | Q93 |
| Image: Table 11-4 D B H T S L U offsets | Q94 |
| Image: Table 11-4 MonthEnd etc | Q95 |
| Image: Table 11-4 Week / WeekOfMonth | Q96 |
| Image: Table 11-4 anchored quarterly/annual | Q97 |
| Image: Q-JAN vs BQ-JAN | Q98 |
| Anchored offsets in code | Q99 |
| Image: naive vs aware | Q100 |
| RU notebook: shift freq Y / -3 D | Q101 |
| RU notebook: rollforward count / resample count | Q102 |
| RU notebook: tz_convert aware series | Q103 |

## Lecture 12: Time series (periods, resampling, moving windows) — 75 terms, 75 questions

| Term | Question |
|---|---|
| Period definition | Q1 |
| pd.Period A-MAR | Q2 |
| start_time / end_time | Q3 |
| Period arithmetic p + 5, p - 2 | Q3 |
| Period integer shift | Q4 |
| Period difference | Q5 |
| period_range | Q6 |
| PeriodIndex returned | Q7 |
| PeriodIndex from strings Q-DEC | Q8 |
| asfreq | Q10 |
| asfreq how start/end | Q11 |
| A-JUN fiscal year | Q12 |
| Superperiod Aug-2007 | Q13 |
| A-SEP series asfreq | Q15 |
| Q-JAN | Q16 |
| Quarterly asfreq D start/end | Q17 |
| p4pm second-to-last business day 4 PM | Q18 |
| to_timestamp | Q18 |
| Q-JAN period_range | Q19 |
| to_period | Q20 |
| pts = ts.to_period() | Q21 |
| to_period('M') duplicates | Q22 |
| Non-overlapping timespans | Q23 |
| to_timestamp(how='end') | Q24 |
| PeriodIndex from arrays (macrodata) | Q25 |
| PeriodIndex(year=, quarter=) | Q25 |
| Resampling definition | Q27 |
| Downsampling vs upsampling | Q28 |
| resample API like groupby | Q29 |
| resample('M').mean() | Q30 |
| kind='period' | Q31 |
| resample 5min sum | Q32 |
| closed='right' | Q33 |
| label='right' | Q34 |
| closed / label meaning | Q35 |
| loffset | Q36 |
| OHLC definition | Q37 |
| ohlc() | Q38 |
| Upsampling asfreq | Q39 |
| ffill / ffill(limit=2) | Q40 |
| limit meaning | Q41 |
| W-THU different day | Q42 |
| Resampling with periods A-DEC | Q43 |
| Q-DEC | Q9 |
| annual to quarterly ffill | Q45 |
| convention='end' bfill | Q46 |
| close_px resample('B').ffill() | Q47 |
| Moving window functions | Q48 |
| rolling mean | Q49 |
| rolling requires non-NA | Q50 |
| min_periods | Q51 |
| min_periods meaning | Q52 |
| expanding | Q53 |
| expanding definition | Q54 |
| rolling('20D') | Q55 |
| time-based window | Q56 |
| Exponentially weighted functions | Q57 |
| span | Q58 |
| ewm mean | Q59 |
| Simple MA vs EW MA plot styles | Q60 |
| pct_change | Q61 |
| Binary moving window corr | Q62 |
| DataFrame rolling corr | Q63 |
| rolling corr | Q64 |
| User-defined moving window function | Q65 |
| rolling apply | Q66 |
| percentileofscore | Q67 |
| Image: Figure 11-1 period conversion | Q68 |
| Image: Figure 11-2 Q-DEC Q-SEP Q-FEB | Q69 |
| Q-SEP fiscal year | Q70 |
| Image: Table 11-5 resample args | Q71 |
| Image: Table 11-5 closed / label | Q72 |
| Image: Table 11-5 loffset | Q73 |
| Image: Table 11-5 convention default | Q46 |
| Image: Figure 11-3 closed left/right | Q75 |

## Lecture 13: Advanced pandas — 67 terms, 65 questions

| Term | Question |
|---|---|
| Advanced pandas definition | Q1 |
| MultiIndex | Q2 |
| set_index country year / loc | Q3 |
| stack / unstack / swaplevel / sort_index | Q4 |
| swaplevel().sort_index() | Q5 |
| GroupBy concept | Q6 |
| agg / transform / apply | Q7 |
| agg('mean') vs transform('mean') | Q8 |
| agg(['mean','sum']) | Q9 |
| Categorical benefits | Q10 |
| pd.unique / value_counts | Q11 |
| Dimension table | Q12 |
| take | Q13 |
| Dictionary-encoded representation | Q14 |
| Categories and codes | Q15 |
| astype('category') .categories .codes | Q16 |
| df column to category | Q17 |
| pd.Categorical | Q18 |
| from_codes | Q19 |
| from_codes meaning | Q20 |
| ordered=True | Q21 |
| as_ordered | Q22 |
| qcut with labels Q1..Q4 | Q23 |
| groupby bins agg count min max reset_index | Q24 |
| Better performance with categoricals | Q25 |
| memory_usage | Q26 |
| .cat accessor | Q27 |
| set_categories | Q28 |
| value_counts with unused category | Q28 |
| remove_unused_categories | Q30 |
| Categorical methods table | Q31 |
| rename / reorder categories | Q31 |
| as_unordered | Q31 |
| Dummy variables / one-hot | Q14 |
| get_dummies | Q33 |
| transform constraints | Q34 |
| groupby value mean / transform | Q35 |
| transform lambda x*2 / rank | Q36 |
| normalize function | Q37 |
| unwrapped group operation | Q38 |
| Grouped time resampling | Q39 |
| pd.Grouper | Q40 |
| Grouper meaning | Q41 |
| Method chaining definition | Q42 |
| Chaining benefits | Q43 |
| Chaining key techniques | Q44 |
| dropna/query/assign/sort_values chain | Q45 |
| lambda in assign | Q46 |
| pipe with arguments add_ratio | Q47 |
| pipe meaning | Q48 |
| standardize pipe | Q49 |
| query and filter | Q50 |
| query/filter chain-friendly | Q51 |
| merge how='left' | Q52 |
| merge join types | Q53 |
| inner/left/right/outer | Q54 |
| pivot_table values index columns | Q55 |
| Reshaping wide/long | Q56 |
| melt id_vars | Q57 |
| pivot index columns values | Q58 |
| melt vs pivot | Q59 |
| pipe(clean).pipe(transform).pipe(model) | Q60 |
| Practical applications | Q61 |
| Image: Table 12-1 add_categories | Q62 |
| Image: remove_categories vs remove_unused | Q63 |
| Image: rename / reorder / set categories | Q64 |
| Categorical methods in code | Q65 |

## Lecture 14: Introduction to machine learning — 61 terms, 59 questions

| Term | Question |
|---|---|
| Why make machines learn | Q1 |
| Changing scenarios | Q1 |
| Hard to formalize expertise | Q1 |
| Components T, P, E | Q2 |
| Handwriting recognition | Q3 |
| Robot driving P | Q4 |
| Robot driving E | Q5 |
| Chess learning problem | Q5 |
| Artificial Intelligence | Q7 |
| Classification | Q8 |
| Regression task | Q9 |
| Anomaly detection | Q10 |
| Structured annotation | Q9 |
| Translation | Q12 |
| Clustering | Q13 |
| Clustering unsupervised | Q13 |
| Transcriptions | Q15 |
| Supervised learning | Q14 |
| Unsupervised learning | Q17 |
| Classification vs regression | Q18 |
| Sentiment example | Q19 |
| Salary example | Q20 |
| Partitioning data | Q21 |
| 64/16/20 split | Q22 |
| Training set | Q24 |
| Validation set | Q25 |
| Holdout set | Q26 |
| Holdout never used for tuning | Q27 |
| Why partition | Q28 |
| Cause-and-effect / functional relationships | Q29 |
| Regression function | Q30 |
| Dependent / independent variable | Q31 |
| Assumptions of linear regression | Q32 |
| Linearity | Q33 |
| Independence | Q34 |
| Homoscedasticity | Q32 |
| Normality | Q36 |
| No multicollinearity | Q37 |
| Example regressor student scores | Q38 |
| Convert regression to classification | Q39 |
| Linear regression model y = a + bx + e | Q40 |
| Error term | Q40 |
| beta slope 0.75 | Q41 |
| alpha intercept | Q42 |
| Least squares RSS | Q43 |
| RSS computation | Q44 |
| Cost function MSE | Q45 |
| MSE computation | Q46 |
| Squared errors reason | Q47 |
| OLS estimators | Q48 |
| S_xy / S_xx notation | Q49 |
| Estimators by formula | Q50 |
| OLS fitted equation | Q51 |
| Algorithm steps | Q52 |
| Experience / salary data | Q53 |
| sklearn.linear_model | Q54 |
| Build / fit / predict | Q55 |
| LinearRegression coef_ intercept_ predict | Q56 |
| 2D feature matrix | Q57 |
| train_test_split | Q58 |
| test_size | Q59 |

## Lab 1: Comprehensions; lists, tuples, sets, dicts, functions, files — 31 terms, 34 questions

| Term | Question |
|---|---|
| List comprehension | Q1 |
| Set comprehension removes duplicates | Q3 |
| Dictionary comprehension | Q6 |
| Generator expression | Q7 |
| Exercise 1 squares | Q2 |
| Exercise 2 even numbers | Q9 |
| Exercise 3 uppercase | Q10 |
| Exercise 4 word lengths | Q11 |
| Exercise 5 dictionary initial score | Q12 |
| Exercise 6 unique characters | Q13 |
| Exercise 7 flatten nested list | Q14 |
| Nested comprehension order | Q15 |
| Exercise 8 multiplication table | Q16 |
| Challenge 1 primes | Q17 |
| Challenge 2 grades >= 80 | Q18 |
| Challenge 3 classification | Q19 |
| Conditional expression vs filter | Q20 |
| Alt Lab 1 Part 1 lists append/remove | Q21 |
| List/tuple/set/dict definitions | Q22 |
| Part 2 tuples immutable | Q23 |
| Part 3 set union/intersection/difference | Q24 |
| Part 4 dict add/items | Q25 |
| Part 5 functions greet | Q26 |
| Part 6 files write/read | Q27 |
| Exercises 1-3 sum/avg, tuple first/last, set | Q28 |
| Exercise 4 average grade | Q29 |
| Exercise 5 vowels | Q30 |
| Exercise 6 revenue | Q31 |
| dict.get default | Q31 |
| Exercises 7-8 write/read numbers | Q33 |
| readline end of file | Q34 |

## Lab 2: Built-in data structures — 42 terms, 43 questions

| Term | Question |
|---|---|
| List indices / negative indices | Q1 |
| Assigning list items | Q2 |
| Values in lists (copies of variables) | Q3 |
| Nested list references | Q4 |
| References vs rebinding | Q5 |
| Mixed types | Q6 |
| in / not in | Q7 |
| Slicing | Q8 |
| Slice assignment add/delete | Q9 |
| Step slicing | Q10 |
| append / insert | Q11 |
| pop | Q12 |
| pop default | Q13 |
| len / sum / TypeError | Q14 |
| Combining lists | Q15 |
| Tuples indexing / immutability | Q16 |
| Tuple immutable | Q17 |
| Tuple without parentheses / empty tuple | Q18 |
| Unpacking tuples | Q19 |
| Converting sequence types | Q20 |
| range | Q21 |
| for loop with range(len) | Q22 |
| enumerate | Q23 |
| enumerate start | Q24 |
| Exercise 1 fractions | Q25 |
| Smallest fraction | Q26 |
| Exercise 2 even/odd lists | Q27 |
| Exercise 3 sorted insertion | Q28 |
| Exercise 4 zip and enumerate | Q29 |
| zip definition | Q30 |
| Option 1 largest and index | Q31 |
| Option 1 positives / smallest odd | Q32 |
| Option 2 greater than neighbours | Q33 |
| Option 2 larger than previous | Q34 |
| Image: Exercise 1 sample run multiplication | Q35 |
| Image: Exercise 1 division 5/10 | Q35 |
| Image: Exercise 1 smallest fraction | Q38 |
| Image: Exercise 2 sample run | Q39 |
| Image: Exercise 3 sample run sorted | Q40 |
| Image: Exercise 3 List contains | Q41 |
| Image: stop input | Q42 |
| analyze_students | Q43 |

## Lab 3: Files — 22 terms, 22 questions

| Term | Question |
|---|---|
| print to file | Q1 |
| print vs write newline | Q2 |
| write returns count | Q3 |
| mode 'w' | Q1 |
| mode 'a' | Q4 |
| read | Q6 |
| with statement | Q7 |
| iterating lines | Q8 |
| end='' | Q8 |
| Exercise 1 blank line | Q9 |
| Exercise 2 count string | Q11 |
| FileNotFoundError | Q12 |
| Option 1 Task 1 two integers | Q13 |
| Option 1 Task 2 reverse line | Q14 |
| Option 2 Task 1 read and split | Q15 |
| split() whitespace | Q16 |
| Option 2 Task 2 readlines reverse | Q17 |
| readlines | Q18 |
| Image: mode table a | Q19 |
| Image: mode table w | Q4 |
| Image: mode table r | Q21 |
| Image: Option 2 Task 2 Zen sample | Q22 |

## Lab 4: NumPy tasks and NumPy I/O — 21 terms, 21 questions

| Term | Question |
|---|---|
| Moving average convolve | Q1 |
| Moving average cumsum | Q2 |
| Moving average length | Q3 |
| Index of 5th repetition | Q4 |
| Zero-based 5th match | Q5 |
| Drop nan | Q6 |
| NaN != NaN | Q7 |
| ~ invert mask | Q8 |
| Three formats | Q9 |
| np.save / np.load | Q10 |
| np.savetxt / np.loadtxt | Q11 |
| savetxt delimiter | Q12 |
| min/max/mean per city | Q13 |
| axis=0 per city | Q14 |
| argmax hottest day | Q15 |
| z-scores | Q16 |
| z-score definition | Q17 |
| Most cities above average | Q18 |
| All cities below 0 mask | Q19 |
| stats.csv | Q20 |
| random seed | Q21 |

## Lab 5: DataFrames — 49 terms, 49 questions

| Term | Question |
|---|---|
| Empty DataFrame | Q1 |
| From ndarrays | Q2 |
| From list of dicts | Q3 |
| List of dicts column labels | Q4 |
| From dict of lists | Q5 |
| columns parameter order | Q6 |
| From Series | Q7 |
| DataFrame(seriesA) | Q8 |
| List of Series rows | Q9 |
| Dict of Series | Q10 |
| Dict of Series union | Q11 |
| Adding new column | Q12 |
| Broadcast scalar | Q13 |
| Adding new row loc | Q14 |
| ResultDF[:] = 0 | Q15 |
| drop axis=0 / axis=1 | Q16 |
| drop duplicated label | Q17 |
| duplicate label removed | Q18 |
| rename index / columns | Q19 |
| rename unchanged labels | Q20 |
| loc on default index | Q21 |
| Label indexing and slicing | Q22 |
| loc slice inclusive | Q23 |
| Boolean indexing | Q24 |
| Attributes index/columns/shape/size/T | Q25 |
| values attribute | Q4 |
| size | Q27 |
| T transpose | Q28 |
| empty | Q29 |
| dtypes | Q30 |
| tail / first two columns | Q31 |
| Append via concat | Q32 |
| Exercise 3 update / delete / rename | Q33 |
| unique / value_counts / isin | Q34 |
| in on Series checks index | Q35 |
| median / groupby max | Q36 |
| rank highest = 1 | Q37 |
| apply / map / lambda | Q38 |
| Subtract department average | Q39 |
| add with fill_value | Q40 |
| mul with fill_value | Q41 |
| Image: DataFrame diagram rows | Q42 |
| Image: DataFrame diagram columns | Q43 |
| Image: diagram data | Q44 |
| Image: Sales table Ex 1 | Q45 |
| Image: Sales dtypes | Q46 |
| Image: Sales2 2018 table | Q47 |
| Image: append Sales2 axis=1 | Q47 |
| Image: transpose / Ursula / delete 2014 | Q49 |

## Lab 6: Sorting, groupby, pivot, missing values, file formats — 41 terms, 41 questions

| Term | Question |
|---|---|
| sort_values syntax | Q1 |
| sort descending / multiple columns | Q2 |
| Multiple sort keys meaning | Q3 |
| Boolean filter df.UT == 2 | Q4 |
| groupby size / first / get_group | Q5 |
| groups attribute | Q6 |
| get_group meaning | Q7 |
| groupby multiple / aggregate mean | Q8 |
| agg mean var std quantile | Q9 |
| quantile default | Q10 |
| reset_index / drop / set_index | Q11 |
| reset_index meaning | Q12 |
| set_index meaning | Q13 |
| inplace | Q14 |
| pivot | Q15 |
| pivot NaN | Q16 |
| pivot multiple values | Q17 |
| pivot vs pivot_table duplicates | Q18 |
| pivot ValueError | Q19 |
| pivot_table syntax | Q20 |
| pivot_table aggfunc list | Q21 |
| pivot_table aggfunc dict | Q22 |
| isnull / any / sum | Q23 |
| Total missing | Q24 |
| Percentage with NaN | Q25 |
| Misleading percentage | Q26 |
| dropna | Q27 |
| dropna how='any' | Q28 |
| fillna(0) / pad | Q29 |
| fillna pad meaning | Q30 |
| auto-mpg loading | Q31 |
| na_values='?' | Q31 |
| auto-mpg max mileage / mean cylinders / weight | Q15 |
| displacement by cylinders | Q34 |
| json_normalize | Q35 |
| read_excel sheet_name=None | Q36 |
| CSV vs Pickle recommendation | Q37 |
| SQLite to_sql / read_sql | Q38 |
| on_bad_lines | Q39 |
| Median fill | Q40 |
| Feather | Q41 |

## Lab 7: Combining data (concat, joins, reshaping) — 42 terms, 44 questions

| Term | Question |
|---|---|
| Loop / comprehension / glob | Q1 |
| glob wildcard | Q2 |
| glob sorted files | Q3 |
| Olympic medal columns | Q4 |
| reindex with another index | Q5 |
| reindex missing labels NaN | Q6 |
| index_col=(0, 1) | Q7 |
| header=None names | Q8 |
| Scalar multiplication | Q9 |
| divide axis='rows' | Q10 |
| / aligns with columns | Q11 |
| pct_change * 100 | Q12 |
| bronze + silver / add fill_value | Q13 |
| Chaining add | Q14 |
| Exercise 2 Fahrenheit to Celsius | Q15 |
| append vs concat | Q16 |
| _append | Q17 |
| concat Series index | Q18 |
| ignore_index / reset_index(drop=True) | Q20 |
| Exercise 3 rows | Q21 |
| Appending DataFrames different columns | Q22 |
| Concatenating columns outer | Q23 |
| keys MultiIndex rows | Q24 |
| keys on columns / dict | Q25 |
| dict keys as keys | Q26 |
| hstack / vstack / concatenate | Q27 |
| Incompatible dimensions | Q28 |
| axis=1 rows must match | Q29 |
| Inner join concat | Q30 |
| inner vs outer | Q31 |
| Exercise 4 medals inner join | Q32 |
| Exercise 5 split and concat with source | Q33 |
| Results with at least one score | Q34 |
| combine_first | Q35 |
| combine_first meaning | Q36 |
| melt value_vars var_name value_name | Q37 |
| pivot back to wide | Q38 |
| student_id and year needed | Q39 |
| Hierarchical index / xs | Q40 |
| xs meaning | Q41 |
| Image: join Venn diagram | Q42 |
| DataFrame.from_dict / orient | Q43 |

## Lab 8: Plotting data — 32 terms, 33 questions

| Term | Question |
|---|---|
| Histogram df.plot(kind='hist') | Q1 |
| bins | Q2 |
| hist patches / legend | Q3 |
| Histogram customization | Q4 |
| fill=False | Q4 |
| Scatter plt.scatter | Q6 |
| title / xlabel / ylabel | Q7 |
| Scatter customization s marker edgecolor | Q8 |
| s / marker / edgecolor meaning | Q9 |
| Box plot | Q10 |
| Quartiles | Q11 |
| Stacked bar with bottom | Q13 |
| plt.bar bottom concept | Q12 |
| plt.axis | Q14 |
| xticks | Q15 |
| Horizontal barh left | Q16 |
| yticks | Q17 |
| Hatch patterns | Q18 |
| DataFrame stacked bar | Q19 |
| Pie from DataFrame | Q20 |
| Pie labels from index | Q21 |
| explode | Q22 |
| autopct / shadow / startangle | Q23 |
| axis('equal') | Q25 |
| Exercise 1 stacked bar by month | Q26 |
| Exercise 1 data | Q27 |
| Exercise 2 pie charts | Q28 |
| plt.show | Q29 |
| Image: Kazakhstan regions table | Q30 |
| Image: capitals | Q31 |
| Image: table columns | Q32 |
| Image: Exercise 2 plt.pie | Q33 |

## Lab 9: Group by — 51 terms, 51 questions

| Term | Question |
|---|---|
| Ways of grouping | Q1 |
| Ambiguous key ValueError | Q2 |
| class / order example | Q3 |
| get_letter_type | Q4 |
| groupby function axis=1 | Q1 |
| Series groupby level=0 first/last/sum | Q6 |
| Sorting groups sort=False | Q7 |
| sort=False meaning | Q8 |
| get_group | Q9 |
| dropna True / False | Q10 |
| dropna default | Q11 |
| groups attribute / len | Q12 |
| len(grouped) | Q13 |
| gb.max() gender | Q14 |
| MultiIndex level grouping | Q15 |
| s.sum(level=) removed | Q16 |
| Grouper level and column | Q17 |
| Grouper meaning | Q18 |
| Column selection grouped["C"] | Q19 |
| Iterating groups | Q20 |
| Selecting group tuple | Q21 |
| Transformation standardize | Q22 |
| Transformed mean 0 std 1 | Q23 |
| transform max - min | Q24 |
| rolling(100) smoothing | Q25 |
| Filtration Series | Q26 |
| Filtration DataFrame | Q27 |
| filter meaning | Q28 |
| filter dropna=False | Q29 |
| Exercise 1-4 items_ordered | Q30 |
| Exercise 5 states | Q31 |
| Exercise 6 max/min per item | Q32 |
| Exercise 7 orders per customer | Q33 |
| Named aggregation | Q34 |
| Exercise 10 na_values | Q35 |
| crosstab makers body styles | Q36 |
| isin makers | Q37 |
| crosstab with drive_wheels | Q38 |
| Exercise 9 rollercoaster filter | Q39 |
| Exercise 8 holidays pivot | Q40 |
| Exercise 8.1-8.3 plane filters | Q41 |
| Pivot averages rows | Q42 |
| Berlin coach / Paris train | Q43 |
| Exercise 9 rollercoaster | Q44 |
| Rollercoaster columns | Q45 |
| Exercise 10.1 crosstab body styles | Q46 |
| Exercise 10.1.2 curb weight | Q47 |
| Exercise 10.2 drive wheels / mercedes | Q48 |
| mercedes spelling | Q49 |
| Exercise 10.3.2 min length | Q50 |
| imports-85 missing values | Q51 |

## Lab 10: Time series — 65 terms, 65 questions

| Term | Question |
|---|---|
| to_datetime Series with None | Q1 |
| to_datetime mixed separators | Q2 |
| dayfirst | Q3 |
| dayfirst meaning | Q4 |
| Timestamp vs to_datetime / DatetimeIndex | Q5 |
| freq="infer" | Q5 |
| freq infer meaning | Q6 |
| format argument | Q7 |
| Assembling from columns | Q8 |
| Required column names | Q9 |
| errors raise / coerce / ignore | Q10 |
| errors meaning | Q11 |
| Epoch unit s / ms | Q12 |
| Unix epoch | Q13 |
| Timestamp from ns tz_localize Asia/Atyrau | Q14 |
| Timestamps to epoch | Q15 |
| origin parameter | Q16 |
| DatetimeIndex from list / date_range | Q17 |
| bdate_range | Q18 |
| date_range vs bdate_range | Q19 |
| periods with start and end | Q20 |
| Linearly spaced | Q21 |
| Frequency aliases BQS / BM / W / C / CBMS | Q22 |
| Custom weekmask holidays | Q23 |
| Timestamp min / max | Q24 |
| Partial string indexing | Q25 |
| dft minute data loc | Q26 |
| Partial vs exact timestamp slice | Q27 |
| IndexSlice | Q28 |
| Exact indexing datetime | Q29 |
| truncate vs slicing | Q30 |
| truncate explanation | Q31 |
| isocalendar | Q32 |
| is_leap_year | Q33 |
| shift / shift freq D / BDay | Q34 |
| asfreq BDay pad | Q35 |
| pad meaning | Q36 |
| resample sum / mean / ohlc | Q37 |
| Upsampling 250L | Q38 |
| 250L meaning | Q39 |
| Sparse resampling | Q40 |
| Sparse rounding reason | Q41 |
| Resampler aggregation | Q42 |
| r.agg list | Q43 |
| Exercise 1 last two actions | Q44 |
| Exercise 2 projects | Q45 |
| Image: datetime properties table dayofweek | Q46 |
| Image: properties dayofyear/quarter/days_in_month/is_* | Q47 |
| Image: date / time / timetz | Q48 |
| Image: dayofyear / weekofyear | Q49 |
| Image: quarter | Q50 |
| Image: is_*_start/end | Q51 |
| Image: microsecond / nanosecond | Q9 |
| Image: Exercise 1 users table | Q53 |
| Image: user 4 NULL | Q54 |
| Image: Exercise 2 projects desired output | Q55 |
| Image: consecutive tasks rule | Q56 |
| Image: IWS Ex 3 attendance birthday | Q57 |
| Image: birthday month/day | Q58 |
| Image: IWS Ex 4 cycle time | Q59 |
| Image: cycle time definition | Q60 |
| MultiIndex.from_product | Q61 |
| to_offset | Q63 |
| round with to_offset | Q64 |
| infer_datetime_format | Q65 |

## Practice 1: Python fundamentals and NumPy intro — 35 terms, 36 questions

| Term | Question |
|---|---|
| list / tuple / dict / set literals | Q1 |
| set duplicates | Q2 |
| Jupyter ? | Q3 |
| Tab completion | Q4 |
| Local variable in function | Q5 |
| Local scope | Q6 |
| tuple append error | Q7 |
| // / % ** | Q8 |
| while loop | Q9 |
| triple-quoted string | Q10 |
| Functions with default parameters | Q11 |
| default arguments meaning | Q12 |
| Comparison operators chain | Q13 |
| ord / string comparison | Q14 |
| ord meaning | Q15 |
| list negative index / mixed add | Q16 |
| tuple() / single-element tuple / unpack * | Q17 |
| * unpacking | Q18 |
| tuple unpacking | Q19 |
| convert tuple to list/set/string | Q20 |
| dict add / delete / KeyError | Q21 |
| nested dict / type keys | Q22 |
| dict constructor / comprehension / fromkeys | Q23 |
| json.loads | Q25 |
| dict view objects | Q26 |
| dynamic view | Q27 |
| list / sorted / in / len | Q28 |
| merging dicts | Q29 |
| comparing dicts | Q30 |
| items loop | Q31 |
| numpy arange shape slicing | Q32 |
| shape in place | Q33 |
| odd numbers / arithmetic / geometric | Q34 |
| Fibonacci | Q35 |
| say_hello | Q36 |

## Practice 3: Functions and modules — 29 terms, 29 questions

| Term | Question |
|---|---|
| def syntax | Q1 |
| while in function | Q2 |
| format | Q3 |
| math.sqrt / return | Q4 |
| wage overtime | Q5 |
| return meaning | Q6 |
| None return | Q7 |
| module | Q8 |
| area / circumference | Q9 |
| docstring | Q10 |
| import vs from import | Q11 |
| dir() | Q12 |
| factorial recursion | Q13 |
| recursion meaning | Q14 |
| base case | Q14 |
| Exercise 2 calling card | Q16 |
| elif order | Q17 |
| Exercise 3 iterative | Q18 |
| Exercise 3 recursive | Q19 |
| Russian peasant idea | Q20 |
| Exercise 1 geometry | Q21 |
| Image: Ex 1 rectangle sample | Q22 |
| Image: Ex 1 circle area = circumference | Q23 |
| Image: Ex 1 right triangle | Q24 |
| Image: Ex 1 polygon | Q25 |
| Image: calling card sample run 24 | Q26 |
| Image: 8 × 38 worked example | Q27 |
| Image: recursive definition odd | Q28 |
| Image: recursive definition even | Q28 |

## Practice 4: NumPy arrays — 33 terms, 33 questions

| Term | Question |
|---|---|
| Mixed types -> strings | Q1 |
| One dtype | Q2 |
| ndim / shape / size / dtype / itemsize | Q3 |
| itemsize | Q4 |
| ndim | Q5 |
| dtype=float / zeros / ones / arange | Q6 |
| arange(-2, 24, 4) slicing reverse | Q7 |
| 2-D slicing | Q8 |
| * and @ | Q9 |
| * vs @ | Q10 |
| ** / % / / | Q11 |
| transpose | Q12 |
| sort / sort axis=0 | Q13 |
| sort default rows | Q14 |
| concatenate axis | Q15 |
| reshape | Q16 |
| split indices | Q17 |
| split meaning | Q18 |
| split equal parts error | Q19 |
| split integer N | Q20 |
| max / min / sum / mean axis | Q21 |
| axis=1 per row | Q22 |
| notebook comment error | Q23 |
| std | Q24 |
| loadtxt skiprows / unpack | Q25 |
| skiprows / unpack meaning | Q26 |
| genfromtxt filling_values | Q27 |
| genfromtxt advantage | Q28 |
| savetxt fmt | Q29 |
| Exercise 1-2 arrays | Q30 |
| Exercise 3 sqrt round | Q31 |
| Exercise 4 myarray4 | Q32 |
| array_split | Q33 |

## Practice 5: pandas Series — 25 terms, 25 questions

| Term | Question |
|---|---|
| PANel DAta | Q1 |
| pip install | Q2 |
| Series and DataFrame | Q3 |
| Series from list with index | Q4 |
| Series from ndarray / dict | Q5 |
| dict keys as index | Q6 |
| Indexing labels / positions | Q7 |
| iloc recommendation | Q8 |
| Altering index | Q9 |
| Slicing positional / label / reverse | Q10 |
| Slice end inclusive/exclusive | Q11 |
| Modification by slices | Q12 |
| name / index.name / values / size / empty | Q13 |
| head / count / tail | Q14 |
| head default 5 | Q15 |
| count meaning | Q16 |
| add / fill_value | Q17 |
| Alignment | Q18 |
| sub / mul / div fill_value | Q19 |
| Exercise 1 | Q20 |
| Exercise 2 Vowels | Q21 |
| Exercise 3 | Q22 |
| Rename MTseries | Q23 |
| Image: seriesA + seriesB table NaN | Q24 |
| Image: add fill_value=0 table | Q25 |

## Practice 6: Descriptive statistics — 22 terms, 21 questions

| Term | Question |
|---|---|
| max / numeric_only | Q1 |
| numeric_only meaning | Q2 |
| max axis=1 | Q3 |
| axis=1 row-wise | Q4 |
| min for Chip | Q5 |
| sum / sum axis=1 | Q6 |
| count / count axis=1 | Q7 |
| mean axis=1 Belle | Q8 |
| median UT1 | Q9 |
| mode | Q10 |
| mode Series | Q11 |
| quantile default median | Q12 |
| quantile .25 .75 | Q13 |
| var / std | Q14 |
| n - 1 | Q15 |
| describe | Q16 |
| aggregate list / axis=1 | Q17 |
| Product exercise | Q18 |
| loc[len(df)] add row | Q21 |
| Image: Product table | Q18 |
| Product add rows | Q19 |
| Product columns | Q20 |

## Practice 7: Merging data — 25 terms, 25 questions

| Term | Question |
|---|---|
| merge extends concat | Q1 |
| merge on common columns | Q2 |
| inner join default | Q3 |
| population / cities merge | Q2 |
| merge all columns vs on='NOC' | Q5 |
| all columns few rows | Q6 |
| _x / _y suffixes | Q7 |
| suffixes on multiple columns | Q8 |
| left_on / right_on | Q9 |
| left_on meaning | Q10 |
| Exercise 2.1 rows | Q11 |
| how inner/left/right/outer | Q12 |
| left join meaning | Q13 |
| .join how | Q14 |
| .join default | Q15 |
| join with suffixes outer | Q16 |
| lsuffix required | Q17 |
| Exercise 4.3 students midterm | Q18 |
| Exercise 4.4 right/left merges | Q19 |
| Empty inner merge | Q20 |
| merge_ordered outer | Q21 |
| merge_ordered austin houston | Q22 |
| fill_method='ffill' | Q23 |
| ffill meaning | Q24 |
| from_dict default orient | Q25 |

## Practice 8: Plotting with Matplotlib — 38 terms, 39 questions

| Term | Question |
|---|---|
| plt.plot line | Q1 |
| plot(x, y, **kwargs) | Q2 |
| xlabel / ylabel / title / yticks | Q3 |
| grid | Q4 |
| yticks meaning | Q5 |
| marker / markersize / color / linewidth / linestyle | Q6 |
| linestyle strings | Q7 |
| height/weight task | Q8 |
| DataFrame.plot default kind | Q9 |
| plot kinds | Q10 |
| weekly sales line plot | Q11 |
| x-axis index | Q12 |
| bar chart x='Weekday' | Q13 |
| x= meaning | Q14 |
| edgecolor linewidth linestyle bars | Q15 |
| seaborn whitegrid | Q16 |
| 2x2 dashboard | Q17 |
| Correlation matrix | Q18 |
| Diagonal = 1 | Q19 |
| Correlation vs causation | Q20 |
| Box plot elements | Q21 |
| Histogram bins | Q22 |
| product_price map | Q23 |
| Image: pyplot functions table | Q24 |
| Image: savefig / legend | Q25 |
| Image: markers point pixel circle square | Q26 |
| Image: triangle markers | Q27 |
| Image: tri / octagon markers | Q28 |
| Image: pentagon / plus / star / hexagon | Q29 |
| markers in code | Q6 |
| Image: X11 vs xkcd colours | Q31 |
| named colours to_hex | Q32 |
| Image: kind list density | Q33 |
| Image: tickets sold exercise | Q34 |
| Image: GDP growth figure | Q35 |
| DataFrame.plot signature | Q36 |
| logx / logy / loglog | Q37 |
| subplots layout secondary_y colormap | Q38 |

## Practice 9: Aggregation — 19 terms, 19 questions

| Term | Question |
|---|---|
| Aggregation function | Q1 |
| agg list | Q2 |
| agg dict per column | Q3 |
| agg axis columns / rows | Q4 |
| axis columns meaning | Q5 |
| phone data count / max / sum / nunique | Q6 |
| nunique | Q7 |
| value_counts months | Q8 |
| dateutil dayfirst | Q9 |
| groupby month / month+item | Q10 |
| Statistics table | Q11 |
| sem | Q11 |
| cumsum / cumprod / cummax / cummin | Q13 |
| mad / sem / skew | Q14 |
| mad removed | Q15 |
| Exercises 1-5 sums | Q16 |
| nunique salesmen | Q17 |
| Exercise check | Q18 |
| Image: orders table | Q19 |

## Practice 10: Time series — 33 terms, 33 questions

| Term | Question |
|---|---|
| resample 30S | Q1 |
| tz_localize UTC / tz_convert Asia/Almaty | Q2 |
| Kazakhstan zones | Q3 |
| to_period / to_timestamp | Q4 |
| period_range Q-NOV | Q5 |
| to_datetime mixed inputs | Q6 |
| date_range H / tz Asia/Oral | Q3 |
| resample 2H mean | Q8 |
| day_name / Timedelta / BDay | Q9 |
| Timedelta 7 day mistake | Q10 |
| Timedelta vs BDay | Q11 |
| Series of dates / periods dtypes | Q12 |
| NaT Timestamp Timedelta Period | Q13 |
| NaT equality | Q13 |
| Timestamp constructors / Period | Q15 |
| DatetimeIndex vs PeriodIndex | Q16 |
| Exercise 1 datetime objects | Q17 |
| Exercise 2 first day 3 months before | Q18 |
| Exercise 3 Nauryz | Q19 |
| Task 1 convert / inspect | Q20 |
| Task 2 reindex / ffill | Q21 |
| Task 3 shift / diff | Q22 |
| Task 4 daily resample | Q23 |
| Task 5 time zones | Q24 |
| Same instant | Q25 |
| Task 5.4 DateOffset hours | Q26 |
| Task 6 periods | Q27 |
| Task 7 rolling vs ewm | Q28 |
| ewm faster | Q29 |
| Image: concepts table date times | Q30 |
| Image: creation methods | Q31 |
| Image: date offsets no array class | Q32 |
| to_timedelta / timedelta_range | Q33 |
