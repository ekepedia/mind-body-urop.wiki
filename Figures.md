This is an example piece of code to export a figure properly scaled.

```
% New Figure
f = figure;

.
.
.

% Set Figure Scaling
set(f, 'PaperUnits', 'inches');
x_width = 7.25*1.2; y_width = 9.125*1.2;
set(f, 'PaperPosition', [0 0 x_width y_width]); 

% Save Figure
save_fig(f, figfilename, SAVE);
```