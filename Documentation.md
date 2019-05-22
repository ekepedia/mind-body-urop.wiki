## Reading In EDA Data

To extract the EDA data from the `.csv` files, use the `extract_eda_data()` function in the following way:

```
patient = "P01";

% EDA File Names
left_eda_filename = sprintf("%s/E4_L/EDA.csv", patient);
right_eda_filename = sprintf("%s/E4_R/EDA.csv", patient);
left_eda_start_filename = sprintf("%s/E4_L/t_start.txt", patient);
right_eda_start_filename = sprintf("%s/E4_R/t_start.txt", patient);

% Load EDA Data
[ global_start_time, left_eda, right_eda, left_eda_dt, right_eda_dt ] = extract_eda_data(...
    left_eda_filename, right_eda_filename, ...
    left_eda_start_filename, right_eda_start_filename);
```

Note that the function expects the eda file to be a `.csv` file formatted in the following way:

```
4,             (sampling frequency)
0,             (first sample)
0.835227,      (second sample)
1.18137,       (etc.)
1.619548,
```