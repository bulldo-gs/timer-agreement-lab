# Do the two lab timers agree?

Two timers recorded the same 12 toy-car runs. A physics club wants them to agree within three seconds. Start with a scatterplot and a plot of the paired differences. Predict what will change when you subtract a documented eight-second delay from one timer.

[Open the editable Google Colab lesson](https://colab.research.google.com/github/bulldo-gs/timer-agreement-lab/blob/main/timer-agreement.ipynb) · [Read the notebook with its plots](timer-agreement.ipynb) · [Download the data for Sheets](https://raw.githubusercontent.com/bulldo-gs/timer-agreement-lab/main/timer-pairs.csv)

## Use it in class

1. Ask each student to choose a plot for deciding whether the timers agree. Have them write their answer before reading the calculated summaries.
2. Run the notebook from top to bottom. In Colab, sign in to connect a runtime, or download the notebook for a local Jupyter kernel with Python 3.10+ and Matplotlib.
3. Change `b_offset_seconds` from 0 to 8. Rerun that cell and the cells below it. Ask for a one-sentence conclusion about the twelve paired runs, with units.
4. For another group, change the documented timing delay and the club’s acceptable tolerance. Ask what would need testing on a new set of independent runs.

## Run in a browser without signing in

Download the [notebook file](https://raw.githubusercontent.com/bulldo-gs/timer-agreement-lab/main/timer-agreement.ipynb) and save it with the `.ipynb` extension. Open [JupyterLite](https://jupyterlite.github.io/demo/lab/index.html), choose **Upload Files** in its file browser and select the notebook. Double-click the file, choose Python (Pyodide) if prompted, then select **Run → Run All Cells**. Change the offset to 8 and run the cells again. The result should show **12/12 paired runs** inside the three-second tolerance. This JupyterLite runtime keeps the working copy in your browser.

The data are fictional and included in the notebook. For a spreadsheet version, import the CSV into Google Sheets. Compute each pair’s average and Timer B minus Timer A in separate columns. Plot the difference against the average. Use the original columns for the comparison scatterplot.

Bland and Altman discuss the choice of axis in their [method-comparison paper](https://www-users.york.ac.uk/~mb55/meas/diffplot.htm). The [bulldo.gs classroom plot activities](https://bulldo.gs/demos/regression-residuals/) include separate lessons on residuals and influential points. You may adapt and redistribute this notebook and its original dataset under the [MIT license](LICENSE).
