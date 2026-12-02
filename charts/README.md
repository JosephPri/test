# Charts

Every chart you export goes here: a JSON spec (your website will load these) and a PNG image (for your team's coherence note).

**Name them** with your chapter number first, so teammates' files never clash:

| File | What it is |
|---|---|
| `chapter1_chart1.json`, `chapter1_chart1.png` | Chapter 1's first chart |
| `chapter1_chart2.json`, `chapter1_chart2.png` | Chapter 1's second chart, if you have one |
| `chapter1_dashboard.json` | Chapter 1's dashboard |

Lowercase, no spaces.

**Size, which matters:**
- **Don't use Git LFS.** GitHub Pages won't serve files stored with Git LFS, so the chart won't draw on your website.
- **Keep each JSON file under 80 MB.** A chart's JSON file contains the data it draws, so aggregate in pandas first (counts, means, one row per group) and chart the result rather than every raw row.
