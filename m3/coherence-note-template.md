# Lab 10: Our team's coherence note

<!-- One scribe types this file. Save it in your repo as m3/coherence-note.md.
     The instructions for each part, and a worked example, are on the Lab 10 page on PrairieLearn.
     Replace every [bracketed] prompt, and add or delete rows so there is one per member. -->

> **This note is for your team, not for us.** Nobody grades it. If you do it well, M4 is easier: most of what you write here goes straight onto your website.

**Team:** [CGroup-27]
**Lab section:** [Thu]
**Present today:** [Joseph, Ian, Mohak, Ezra, Finley]
**Scribe:** [Ian]

---

## Part 1: Our story

### 1. Our story question
For beginner investors with little to no background knowledge about stocks, which attritutes tell us about investment risk, and how much does each attribute tell us

### 2. Each chapter's finding, in one sentence

Use a finding verb (fell, doubled, outpaced), not a topic verb (shows, explores). **Bold** the verb.

| Chapter | Author | Finding |
|---|---|---|
| 1 | Ezra | The typical financial services company is about **70 times** larger than the typicla real estate company |
| 2 | Finley | Stocks with higher foward PE tends to be **more stable** companies, but they did not differ too much from mid/low pe |
| 3 | Ian | Stocks with a greater number of analyst opinions tend to have a **wider** price target spread |
| 4 | Joseph | The **higher** the beta, the more the stock swings, relative to the rest of the market / beta is relative stable across most stocks, except those with high betas (greater than 1.4) |
| 5 | Mohak | The difference between opening and closing price appear as **symmetric positive/ negative spikes** over time with asseymetrical spikes that coincide with major events that pertain to the sector they impact |

### 3. Our team's answer to the story question, in one sentence

Across our 54 columns, we can consider beta, marketcap, and profit, number of analyst opinions, forward pe, opening/ closing price, sector

 there are many factors that we can consider to find what level of risk suits an individual investor, and they all play a part in the overall consideration of what stock to invest in

> If you can't write it in one sentence, your chapters may not tell one story yet. That's something to work on before M4: is your story question too broad, or does one chapter's finding not connect to the others?

*This helps with M4: your conclusion, your chapter headings, and Narrative Coherence.*

---

## Part 2: How our chapters connect

### 4. Our chapter order

| Position | Chapter | Author |
|---|---|---|
| 1 | How do a stock's sector and country change what kind of company a beginner is buying? | Ezra |
| 2 | Do pricier stocks (P/E) look weaker or stronger compared to the less pricier stocks? | Finley |
| 3 | How does relative range of analyst price targets vary with the number of analyst opinions | Ian |
| 4 | How accurate is beta's approximation of both market risk and market movement, and how can that inform a beginner investor's decisions around risk? | Joseph |
| 5 | | Mohak | 

**Why this order:** []

**Would a different order tell a different story? Which order, and is it better?** [ ]

**Within each chapter, does the order of your charts make the argument?** [any changes, or "No changes"]

<!-- If you change the chapter order, update the chapter table in the README and the order on your website. -->

### 5. Each transition

Copy this block once for each transition: Chapter 1 to 2, Chapter 2 to 3, and so on.

#### Chapter [1] to Chapter [2]

- **Relationship:** Qualifies
- **Shared data that shows it:** `debtToEquity`
- **Draft connecting text (2 to 3 sentences):** Thee next chapter’s finding holds across the market as a whole, and my dashboard adds the context for reading it. Typical debt to equity ranges from about 36 in Technology to about 140 in Utilities, so a reader should also look at the sector and country they are buying into.


#### Chapter [2] to Chapter [3]
 - **Relationship**: Extends 
 - **Shared data that shows it**: `Number of analysts`  
 - **Draft connecting text (2 to 3 sentences)**: Continuing the exploration of financial metrics through the view of heavily reviewed stocks. This way we are looking at more reviewed stocks that tend to have a more stable forward PE prediction because more analysts weighed in.

#### Chapter [3] to Chapter [4]

- **Relationship:** The relationship between number of analyst opinions and the price target spreads **extends** across the market cap sizes
- **Shared data that shows it:** `marketCap`
- **Draft connecting text (2 to 3 sentences):** When we extend the analyis between the number of analyst opinions and the price target spread, we can see that across the different market cap sizes, the positive linear association that we have observed remains.

#### Chapter 4 to Chapter 5

- **Relationship**: Extends
- **Shared data that shows it**: `Date`, `Close`, `symbol` 
- **Draft connecting text (2 to 3 sentences)**: Continuing to explore patterns with historical price, we can look at how beta and risk is associated with price changes through time

#### Chapter [5] to Chapter [1]

- **Relationship:** [ ]
- **Shared data that shows it:** [ ]
- **Draft connecting text (2 to 3 sentences):** [ ]

### 6. Bridge check, after M3

| Member | Dashboard bridges to (chapter) | Bridge attribute or subgroup | In the dashboard now? (yes / no) | Changed since Lab 9? If yes, the new bridge and why |
|---|---|---|---|---|
| Ezra | 2 | `debtToEquity` | Yes | Yes |
| Finley | 3 | `Number of analysts` | Yes | Yes |
| Ian | 4 | `marketCap` | Yes | Yes |
| Joseph | 5 | Date`, `Close`, `symbol`  | Yes | Yes|
| Mohak | 1 |  | Yes | Yes|

**Do the bridges still form a ring, with every chapter bridged exactly once?** [Yes]

*This helps with M4: Narrative Coherence, the connecting text between chapters, and the bridge ring.*

---

## Part 3: Is our style consistent?

### 7. Our charts, side by side

<!-- Optional: add one line per chapter so the images show here on GitHub. Use your own file names from charts/. -->

![Chapter 1](../charts/chapter1_chart1.png)
![Chapter 2](../charts/chapter2_chart1.png)
![Chapter 3](../charts/chapter3_chart1.png)
![Chapter 4](../charts/chapter4_chart1.png)
![Chapter 5](../charts/chapter5_chart1.png) 

Check each chapter's charts and its dashboard against what you agreed in Lab 9 (`m3/team-agreement.md`). Write yes or no in each cell, and say what doesn't match.

| Element | Our Lab 9 decision | Ch 1 | Ch 2 | Ch 3 | Ch 4 | Ch 5 |
|---|---|---|---|---|---|---|
| Categorical palette |[Tableau10]  | No | Yes | Yes| No, used shades to rep one difference | |
| Highlight color | "#F28E2B" | Yes | Yes | Yes | No | |
| Number and axis formatting | Percentage Change vs Price Change | Yes | Yes | No, percentage change vs price change | Yes | |
| Title style | Stating our findings as a concise sentence, sentence case | Yes | Yes | Yes | Yes | |
| Interaction conventions | The highlight color always marks the current selection, interactions presence should be explicit as far as possible | Yes | Yes | Yes | Yes | |

### 8. What each person changes for M4

| Member | What I'll change |
|---|---|
| | |
| | |
| | |
| | |
| | |

*This helps with M4: Consistency & Diversity.*

---

## Part 4: Are our chart types different?

**The rule:** every chapter's chart type must be conceptually different from the other chapters' chart types. For example, two chapters shouldn't both be built on a map.

### 9. Each chapter's primary chart type

| Chapter | Author | Primary chart type or mark |
|---|---|---|
| 1 | Ezra| Map |
| 2 | Finley| Parallel Coordinate Line Chart |
| 3 | Ian | Scatterplot linked Chart |
| 4 | Joseph | Line Chart |
| 5 | Mohak |  |

### 10. Are any two conceptually similar?

[Yes]

### 11. If yes

Sometimes changing isn't an option, so don't change anything yet:

1. Tell your TA in the lab.
2. Start an Ed Chat with the instructor and every member of your team. Include links to both chapters in your repo and both chart images. You'll get a decision within 36 hours.
3. While you wait, plan the change below.

- **Who would change, and why?** [Start from analytic tasks: whose tasks would a different chart type serve as well or better? Not who submitted first.]
- **Proposed replacement chart type:** [ ]
- **Is it different from every other chapter's chart type?** [ ]
- **Ed Chat sent on [date] by [name]. Decision:** [ ]

*This helps with M4: Consistency & Diversity, and the completeness checklist.*

---

## Part 5: Before M4

### 12. Our action list

| What | Who | By when | Done? |
|---|---|---|---|
| Act on our own M3 feedback | Everyone | | |
| Style fixes from Part 3 | | | |
| Chart-type change from Part 4 (if any) | | | |
| Chapter order in the README and on the website (if changed) | | | |
| Connecting text on the website, from Part 2 | | | |
| Conclusion: our one-sentence answer, from Part 1 | | | |
| Limitations: at least 3, each traceable to M1's cannot support statement, at least one ethical | | | |
| [add your own] | | | |

> **Limitations aren't part of today's lab, but they still need to get done before M4.** Each one states what can't be claimed, why, and what a reader should not conclude.

*This helps with M4: every part of the team grade, and especially Limitations and Ethical Transparency.*
