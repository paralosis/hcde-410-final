# Holiday Trend Analysis with Wikipedia Page Views
Tiffany Wu
University of Washington
\
**Dataset:** Wikipedia Pageviews Analysis
**Source:** https://pageviews.wmcloud.org/?range=latest-30&project=en.wikipedia.org  (pulled 2026-12-02)
**License / terms of use:** https://gitlab.wikimedia.org/repos/data-engineering/pageviews/-/blob/main/LICENSE?ref_type=heads

The MIT License (MIT)

Copyright (c) 2016-2026 MusikAnimal

Permission is hereby granted, free of charge, to any person obtaining a copy
of this software and associated documentation files (the "Software"), to deal
in the Software without restriction, including without limitation the rights
to use, copy, modify, merge, publish, https://gitlab.wikimedia.org/repos/data-engineering/pageviews/-/blob/main/LICENSE?ref_type=headsdistribute, sublicense, and/or sell
copies of the Software, and to permit persons to whom the Software is
furnished to do so, subject to the following conditions:

The above copyright notice and this permission notice shall be included in all
copies or substantial portions of the Software.

THE SOFTWARE IS PROVIDED "AS IS", WITHOUT WARRANTY OF ANY KIND, EXPRESS OR
IMPLIED, INCLUDING BUT NOT LIMITED TO THE WARRANTIES OF MERCHANTABILITY,
FITNESS FOR A PARTICULAR PURPOSE AND NONINFRINGEMENT. IN NO EVENT SHALL THE
AUTHORS OR COPYRIGHT HOLDERS BE LIABLE FOR ANY CLAIM, DAMAGES OR OTHER
LIABILITY, WHETHER IN AN ACTION OF CONTRACT, TORT OR OTHERWISE, ARISING FROM,
OUT OF OR IN CONNECTION WITH THE SOFTWARE OR THE USE OR OTHER DEALINGS IN THE
SOFTWARE.

## Introduction +
This project analyzes the page views for Wikipedia in the last 6 years (2020-2026) for 6 different holidays (New Years, Lunar New Year, Diwali, Halloween, Thanksgiving, and Christmas). My motivation for this analysis is to look at what trends can appear in searches for holidays, and if it can tell us anything about why some holidays have greater view counts compared to others, and if the drops after a holiday can tell us about their popularity.

## Repository Structure
```
hcde-410-final
├── A5.ipynb # outline for project work
├── A7.ipynb # final project report
├── README.md
├── LICENSE
├── holiday_pageviews.csv # raw data of page views
├── holiday_table.csv # summary table
├── holiday_trends.png
├── total_views.png
```

## Data Sources Used
All data used in this analysis comes from [Wikipedia Pageview Analysis](https://pageviews.wmcloud.org/) and is labelled as `holiday_pageviews.csv` in this project, which shows the dates in the first column to show daily views under each holiday.

## Questions I asked
1.  Which holiday has the overall highest page views in the past 6 years?
2.  How do the view count trends compare for each holiday through a calendar year?
3.  How quickly do view counts drop after a peak for a holiday?

## Limitations
View count data is limited to the search criteria when pulling the data, meaning the counts are only relevant to the date and article names. Since the dataset only gives information on when and how many views were counted for a page, it doesn't give any additional context into the searches made by users that can definitively tell us the behaviors behind search trends. This analysis only looks at the numbers to give suggestions for what the data could tell us about search trends and holidays. Additionally, there are limitations with the dataset being a full representation of users on Wikipedia since page views account for when the pages are loaded and there is no definitive way to differentiate between user views and automated views, even when agents are selected as users. 

### How to re-run the notebook
#### Obtaining the data
To obtain the same dataset used for this project, enter the following criteria for Wikipedia Pageview Analysis:
- Set the date range from 01/01/2020 to 01/01/2026
- Enter the 6 holidays into the page names search bar in the following order; Christmas, New Year, Lunar New Year, Halloween, Diwali, and Thanksgiving.
- Date type: Daily
- Project: en.wikipedia.org
- Platform: All
- Agent: User
- Exclude redirects
Then download as a csv file as `holiday_pageviews.csv` to be used for this analysis. The csv is included because the data is CC0, a gitignore is optional.

#### Re-running the notebook
1. Install packages `pandas`, `matplotlib`, `numpy` using python3 kernel for JupyterLab notebooks.
2. Download the csv file following the steps above in 'Obtaining the data'
3. Open `A7.ipynb` and run all cells
- For step 2 of findings, analyze how quickly page views drop by day 1 and 7 after a peak date, and the difference from day 1 to 7.
- For step 3, analyze the graph for the holidays with the highest to lowest total views.
- For part 4, analyze the graphs for view trends before, during, and after a holiday. Also look at whether any of the holiday graphs go into the shaded area.

### AI Usage
Claude AI was used in this project to help with the coding portions to analyze the dataset and how the code can be used to tie back to my project. Some example input would be "Using this CSV file, could you help code so that I can analyze the dataset based on these research questions? Do you have any questions for me before starting?". I also used AI to help me with checking this notebook file and README to make sure that I had all the necessary content and to help me structure my files, such as the prompt below. Additionally, I checked raw data files and did the analysis of the graphs myself.

---Prompt---
Check my README against these requirements and suggest specific improvements. Don't rewrite it for me.

A good README for this project:
1. Summarizes the project in a few sentences: the research question and why it matters.
2. Explains how to run it: which notebook to open, which packages it needs, and the order of steps.
3. Cites each data source with a link, the date it was downloaded, and its license or terms of use.
4. If the data can't be republished, says where to get it, why it isn't in the repo, and confirms it's excluded with a .gitignore.
5. Points to the LICENSE file.
6. Notes any AI use in the project.

For each requirement, tell me:
- whether my README meets it (yes, partly, or no);
- what's missing or unclear, quoting the line you're referring to;
- one concrete suggestion for fixing it.

Then list the three changes that would help a newcomer most, in order of importance. Finally, tell me one question a reader who has never seen this project would still have after reading it.

Here is my README:

[paste README here]

Here is my repo link, if you can open it:

[paste link here]