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

## Plotting EDA Data

Because the EDA data is zero-padded, plotting the data is as simple as follows:

```javascript
figure;
hold on
plot(left_eda)
plot(right_eda)
hold off
```

This will plot the EDA data with time since the start of the trial on the x-axis. If you would like timestamps, contruct a time vector with the `indextotime(index, start, dt)` function. Remember that you need to convert the `char` timestamps into `datetime` timestamps in order to plot them. This is simple with the `datetime()` function. See below for an example:

```javascript
N = length(left_eda);
Tvec = indextotime(1:N, global_start_time, left_eda_dt);
Tvec = datetime(Tvec);

figure;
hold on
plot(Tvec, left_eda)
plot(Tvec, right_eda)
hold off
```

## Saving Figures

There are a couple functions available to streamline the figure saving process. `scaleFigure(f, x, y)` accepts the current figure and scales it in the set directions. For example, `scaleFigure(f, 2, 1.5)` scales the figure 200% in the x-direction and 150% in the y-direction. `saveFig(f, filename, save?)` accepts a figure and filename as well as a boolean that says whether it should be saved or not. This allows you to set a global variable for the file to disable all saving which removes the needs to comment this code out. Below is an example usage:

```javascript
SAVE = 1

f = figure;
name = sprintf("P01 Left EDA Data");
figfilename = sprintf("plots/%s.jpg", name);

plot(left_eda);

scaleFigure(f, 1.2, 1.2);
saveFig(f, figfilename, SAVE);
```