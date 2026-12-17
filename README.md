# College Football Playoff Success

An analysis of the pre-playoff team characteristics associated with success in the College Football Playoff (CFP), followed by a comparison of the 2026 playoff field with historical CFP teams.

## Project question

What regular-season team characteristics are most associated with advancing in the CFP, and how do the 2026 playoff teams compare with teams from previous CFP seasons?

The analysis uses information available before the playoff selection / start of the playoff. Playoff results are used to define outcomes, not as predictor variables.

## Scope

- Historical CFP seasons: 2016–2019 and 2021–2025.
- The 2020 season is excluded because of its unusual COVID-affected conditions.
- The historical sample contains 52 CFP team-seasons.
- The 12-team format (2024–2025, 24 team-seasons) is the primary comparison for the 2026 field.
- The four-team format (2016–2019 and 2021–2023, 28 team-seasons) is shown separately for context.

## Notebooks

Run the notebooks in order:

1. `01_data_collection.ipynb` — collects CFP outcomes and pre-playoff team metrics, including Elo and advanced statistics.
2. `02_data_analysis.ipynb` — screens candidate metrics and examines their relationships with playoff wins.
3. `03_predictive_model.ipynb` — tests baseline and machine-learning models using forward-chaining validation.
4. `04_2026_team_profiles.ipynb` — compares each 2026 playoff team with historical CFP teams.
5. `05_final_findings.ipynb` — summarizes the main findings and exports presentation-ready charts.

Notebook 01 requires a CollegeFootballData (CFBD) API key. The notebook prompts for the key at runtime; do not save the key in the notebook or commit it to GitHub.

## Main findings

- In the 12-team historical sample, Elo had the strongest positive relationship with playoff wins.
- Offensive passing-down PPA was also strongly and positively associated with playoff wins; overall offensive PPA showed a positive relationship as well.
- More successful teams tended to have stronger defensive efficiency and passing-defense results.
- The 2026 teams have different combinations of strengths and weaknesses; the project emphasizes team profiles rather than forcing them into one composite score.
- The predictive models were not consistently strong enough to provide a dependable ranking of the 2026 field. The historical comparisons and team profiles are the more useful results.

## Important limitations

- The 12-team historical sample contains only 24 team-seasons across two playoff seasons, so its patterns and percentiles are descriptive and can be sensitive to a small number of teams.
- The four-team and 12-team formats have different bracket structures and are analyzed separately before being used as broader context.
- The advanced efficiency metrics are not opponent-adjusted and some measures overlap with one another.
- The initial screen considered 31 metrics. Statistical significance from that screen is exploratory and was not adjusted for multiple comparisons.
- Predictive model performance was limited, especially when evaluated on later seasons. Model scores should not be treated as reliable probabilities or definitive rankings.

## Data and outputs

The notebooks generate intermediate CSV files in the project directory. These files are excluded from version control by `.gitignore`; rerun the notebooks to recreate them.

Notebook 05 exports three charts:
- `cfp_2026_elo_vs_passing_down_ppa.png`
- `cfp_2026_passing_down_vs_defensive_passing.png`
- `cfp_2026_offensive_vs_defensive_ppa.png`

After running Notebook 05, move these PNGs into `figures/` if you want them displayed in the repository. Add selected charts to this README using Markdown image links, for example:

```markdown
![Elo vs. offensive passing-down PPA](figures/cfp_2026_elo_vs_passing_down_ppa.png)
```

## Setup

Python 3.10 or newer is recommended.

```bash
python -m venv .venv
```

Activate the environment, then install dependencies:

```bash
pip install -r requirements.txt
```

Launch Jupyter:

```bash
jupyter lab
```

Open the notebooks in `notebooks/` and run them from 01 through 05.

## Data source

Team records and advanced statistics are collected from the CollegeFootballData API. The project uses the API through `requests`; an API key is required for data collection. See the [CollegeFootballData API documentation](https://api.collegefootballdata.com/api/docs/) for access and endpoint details.
