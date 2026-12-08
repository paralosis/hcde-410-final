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

## Introduction 

## Repository Structure
- A5.ipynb: outline for project work, contains xyz
- A7.ipynb: final project work containing all necessary information for rerunning the analysis with code and research questions
- **Need to add folder that will contain all data files**
    - holiday_pageviews.csv: data of total page views for each holiday from January 1st of 2020 to 2026
    - christmas_pageviews.csv
    - addtl_holiday_pageviews.csv
- LICENSE
- README.md
## Data Sources Used
- All data files can be found in the 'data' folder
- All data used in this analysis comes from [Wikipedia Pageview Analysis](https://pageviews.wmcloud.org/). The license for this data states
...
- The dataset I used in this analysis contains page view counts from 01/01/2020 to 01/01/2026 for Christmas, New Year, Lunar New Year, Halloween, Diwali, and Thanksgiving.

## Questions I asked
1.  Which holiday has the highest peak?
2.  How do the view count trends compare for each holiday through a calendar year?
3.  How quickly do view counts drop after a peak for a holiday? How significant is that drop relative to its baseline level throughout the year and in comparison to previous years?

## Limitations
- View count data comes is limited to the search criteria when pulling the data, meaning the counts are only relevant to the date and article names, also only pulls from Wikipedia and may not be a full representative of all web search data and trends

## How to re-run
### Obtaining raw data
### How to re-run the notebook
- Obtaining the data (how to obtain the data, probably put here or under "Data sources used")
- Open which file, run all cells, needs EX: (Open `A1.ipynb` and run all cells (needs `requests`, `pandas`, `matplotlib`)


Does the README contain…

A list of all data fields and descriptions of what they represent?
- Date: date of daily recorded page view for a holiday page on Wikipedia
- Everything else: holiday names

Where the data came from?
- Wikipedia Pageviews Analysis (already in the header)

A description of how the data was collected, or a link to that description?
- Data was downloaded through [link] + explain steps for obtaining the same data with criteria
- In the search / article search bar, put in the holiday names exactly (..., ..., ...)
- Put the search range from 01/01/2020 to 01/01/2026
- 

A description of any manual operations (e.g. pre-processing, munging) performed on the “raw” data? 
- 

Descriptions of what operations all code files perform?
- 

The overall order of execution of the files in the repo?
- 

Links to any external resources (e.g. externally hosted datasets, metadata descriptions, contact information) that may be necessary for reproducing or validating the analysis?
- 

Any graphs that are published in the article?
- 

- Steps into how the data was downloaded and pulled into a CSV file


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