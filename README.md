# PBS Utah Donor Prospect Analytics

**Chance Hansen · Individual MSBA capstone portfolio**

PBS Utah’s Major Gifts team faced an approximately $2 million annual funding gap and had limited time to review donor prospects. I tested whether giving history could help staff find current donors below $1,200 who might give at least $2,000 the following year. In rolling historical validation on synthetic data, my selected model found about one more upgrade per 1,000 prospects reviewed than a simple giving-history rule. That modest gain made the rule an important benchmark and put the focus on how staff would use the list.

## My notebooks

| Notebook | What I investigated | Read the results |
| --- | --- | --- |
| [Exploratory analysis · R](pbs_eda_chance-hansen.qmd) | Built annual giving totals, checked which information would have been available at each scoring date, and examined which donors later reached $2,000. | [EDA report (HTML)](reports/pbs-eda.html) |
| [Donor ranking · Python](modeling_final_chance-hansen.qmd) | Benchmarked two rounds of models against a giving-history rule and tested whether results held across years, review-list sizes, and donor groups. | [Modeling report (HTML)](reports/donor-ranking.html) |

On each report’s GitHub file page, select **Download raw file**, then open the downloaded HTML in your browser to see the figures, tables, and table of contents.

## What I contributed

I built an individual donor-year analysis in R and a ranking experiment in Python using DuckDB and scikit-learn. My EDA found only **112 next-year $2,000 outcomes across 160,919 eligible donor-years**. In FY2022–FY2025, donors who had previously given at least $1,200 accounted for 47 of 97 upgrades. That distinction matters for stewardship because reconnecting with a former major donor calls for a different conversation than cultivating someone new to that giving level.

![Bar chart showing that donors who gave $500 to $1,199 had the highest next-year upgrade rate.](reports/giving-by-band.png)

*The $500–$1,199 group accounted for 76 of the 112 upgrades, which made current giving a natural benchmark.*

I used earlier fiscal years to select models and measured precision at the number of prospects staff might actually review. At 1,000 reviews, the selected random forest averaged **0.43% precision versus 0.35%** for the giving-history rule in rolling validation. In the exploratory check using FY2025 scores and FY2026 outcomes, the model found five of eight upgrades among donors who were not contacted, compared with four for the rule. The uncertainty interval for the difference included zero. I would use the model as a second source of prospects for staff review.

## What our team delivered

Our team’s final handoff ranked 1,000 households by expected growth in next-year direct giving and paired the list with Giving 360, a workspace for reviewing household history and coordinating outreach. My notebooks address the earlier question of who might reach a specific giving level. The [group sponsor handoff](https://github.com/bog16sh/PBS-Utah-MSBA-Group-Capstone) describes the team’s final approach, prototype, and credits.

The practical value is a manageable review list, shared household context, and fewer duplicate approaches. The historical results show how the ranking would have prioritized review under the case assumptions. A pilot with real data and a household holdout would be needed to measure whether outreach generates additional giving.

## Challenges and what I learned

- **Rare outcomes made small differences hard to trust.** I learned to report the number of upgrades found alongside precision and to test at realistic list sizes. A model that looks promising at 125 reviews may be a different choice at 1,000.
- **The giving definition changed the answer.** In the group evaluation, selected households showed an average increase of about $34,000 in direct giving while recognized giving fell by about $14,000. How a gift is credited can change the ranking, so fundraisers need to agree on which measure represents their goal.
- **Timing and household links changed what we could use.** Campaign responses came from payment records, missing Passport history could reflect consent or account linkage, and one legacy gift could link to several people. I learned to check when a field became available and what each row represents before treating it as a predictor.

## Reproduce the analysis

The saved reports use aggregate results from the synthetic course case. All source tables, donor-level outputs, and fitted models stay outside Git. Running the notebooks requires authorized local copies of the nine course CSVs listed in the notebooks.

1. Install Quarto, R, and Python 3.13. From the repository root, create an ignored `tables/` directory for the course CSVs.
2. Install the R packages and render the EDA.

   ```sh
   Rscript -e 'install.packages(c("data.table", "ggplot2", "scales", "knitr", "lubridate"), repos = "https://cloud.r-project.org")'
   quarto render pbs_eda_chance-hansen.qmd --to html
   ```

3. Install the pinned Python dependencies and render the modeling notebook.

   ```sh
   python3 -m venv .venv
   .venv/bin/python -m pip install -r requirements.txt
   QUARTO_PYTHON="$PWD/.venv/bin/python" quarto render modeling_final_chance-hansen.qmd --execute
   ```

The Python notebook also accepts a local `PBS_TABLES` path. A modeling run can take several minutes and writes its diagnostics and row-level artifacts under the ignored `modeling/` directory. Both notebooks include AI-use notes.
