* [Python memory object sizes](https://habr.com/en/post/458518/)
* [optimization using cython and numba](https://rushter.com/blog/numba-cython-python-optimization/)

* parse ISO timestamp

    from dateutil import parser
    parser.parse('2019-05-19T12:10:25.825Z')

  and use `.timestamp()` to get epoch seconds (float)

* Convert epoch to datetime and truncate to hours:

    pd.to_datetime(b23_1041.ts, unit='s').dt.floor('h')

* [Top 25 pandas tricks](https://github.com/justmarkham/pandas-videos/blob/master/top_25_pandas_tricks.ipynb)
 and more from [Data School](https://github.com/justmarkham/)

* [Plotting with pandas and customizing with matplotlib](http://pbpython.com/effective-matplotlib.html)

* [Scaling pandas with Ray - modin](https://github.com/modin-project/modin)

* [101 NumPy exercises](https://www.machinelearningplus.com/python/101-numpy-exercises-python/)

* [100 Pandas puzzles](https://github.com/ajcr/100-pandas-puzzles)

* [Pandas exercises](https://github.com/guipsamora/pandas_exercises)

* [IPython configuration](https://ipython.org/ipython-doc/3/config/intro.html)

* [Pyplot tutorial](https://matplotlib.org/users/pyplot_tutorial.html)

* Setup commands to run on startup: Create a `.ipython/profile_default/startup/00-numpy.py` file and place commands inside. Such as:

    import numpy as np
    import matplotlib.pyplot as plt

* Better defaults for matplotlib:

    import seaborn as sns
    sns.set()

