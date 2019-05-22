## Reading In EDA Data

To extract the EDA data from the `.csv` files, use the `extract_eda_data()` function in the following way:

```javascript
patient = "P01";

left_eda_filename = sprintf("%s/E4_L/EDA.csv", patient);
right_eda_filename = sprintf("%s/E4_R/EDA.csv", patient);
left_eda_start_filename = sprintf("%s/E4_L/t_start.txt", patient);
right_eda_start_filename = sprintf("%s/E4_R/t_start.txt", patient);

[ global_start_time, left_eda, right_eda, left_eda_dt, right_eda_dt ] = extract_eda_data(...
    left_eda_filename, right_eda_filename, ...
    left_eda_start_filename, right_eda_start_filename);
```

The function returns the left and right eda zero-padded so they are the same length. `global_start_time` tells you the start of the experiment, and `left_eda_dt` tells you the amount of time in milliseconds between each sample in the matrix `left_eda`. Together, these variables allow you to easily construct a time vector for plotting with the `indextotime(index, start, dt)` function.

Note that the function expects the eda file to be a `.csv` file formatted in the following way:

```
4,             (sampling frequency)
0,             (first sample)
0.835227,      (second sample)
1.18137,       (etc.)
1.619548,
```

the start time file should be a `.txt` with a single line containing the start time of collection.

```
12:27:51.000
```

_Note: you *must* include the trailing zeros for Matlab to parse this as a valid time. For example, `12:27:51` would not be valid._