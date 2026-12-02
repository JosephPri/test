# M3: Evidence Selection

| File | Who | What it is |
|---|---|---|
| `chapter1.ipynb`, `chapter2.ipynb`, … | Each member | Your chapter notebook. The number is your chapter number from the team table in the main README. |
| `summary.ipynb` | Team | The team's summary notebook |

Starter notebooks will be added before M3.

**What you submit:** export each notebook as HTML (`chapterN.html`, `summary.html`) and submit those to Gradescope. You can commit the HTML exports here too.

**Your chart exports** (JSON and PNG) go in the `charts/` folder at the top of the repo, not here. From a notebook in this folder:

```python
chart.save("../charts/chapter1_chart1.json")
chart.save("../charts/chapter1_chart1.png")
```

Saving a PNG needs the `vl-convert-python` package. If `chart.save(...png)` gives an error, run `pip install vl-convert-python` and try again.
