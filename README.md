# Personal Budget Tracker

Where does the money actually go each month? This tracker breaks spending down by category, follows the savings rate over time and flags transactions that look out of the ordinary.

**Live case study:** https://jayd409.github.io/projects/personal-budget-tracker/

## Business question
Where does the money go each month, how much is being saved, and which transactions look unusual?

## Approach
- Generates 18 months of income and spending using national household spending averages as a guide.
- Summarises monthly income, expenses, savings rate and spending by category.
- Forecasts the next three months per category with an exponentially weighted trend.
- Flags transactions more than 2.2 standard deviations above their category average.

## Key results
- Average monthly savings of $2286, a 33.6% savings rate.
- 5 transactions flagged as unusual.

## Data
Simulated with a fixed random seed, so every run produces identical results.

## How to run
Requires Python 3.9 or newer.

```bash
git clone https://github.com/jayd409/personal-budget-tracker.git
cd personal-budget-tracker
pip install -r requirements.txt
python main.py
```

Then open `outputs/budget_dashboard.html` in a browser.

## Outputs
- `outputs/budget_dashboard.html`

## Project structure
```
.gitignore
analysis.py
charts.py
data.py
forecast.py
main.py
requirements.txt
utils.py
```

## Tech stack
Python, pandas, NumPy, Matplotlib, Seaborn

## Author
Jay Desai · [desai.p.jay@gmail.com](mailto:desai.p.jay@gmail.com) · [Portfolio](https://jayd409.github.io) · [GitHub](https://github.com/jayd409)
