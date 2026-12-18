# Insurance Portfolio Risk: Monte Carlo Simulation

## Business Question
How much must an insurer collect in premiums, and hold in capital, to cover a year of medical claims for a 1,000-person portfolio, and how does the share of smokers change that?

## Data
Medical Cost Personal Dataset (Kaggle): 1,338 insured people with age, sex, BMI, children, smoker status, region and annual medical charges.
- **Simplifying assumption:** each person's annual charges are treated as the claim cost for one policyholder-year. The data has no separate claim frequency.

## Tools
Python (NumPy, pandas, SciPy, Matplotlib), Jupyter Notebook

## Approach
1. **Explored the loss distribution** by smoker status.
2. **Fitted severity distributions** (lognormal and gamma, by maximum likelihood) to smokers and non-smokers, and compared them with AIC, Kolmogorov-Smirnov tests and Q-Q plots.
3. **Simulated 20,000 years** of portfolio losses two ways: resampling the real data (empirical bootstrap) and using the fitted gamma distributions. The gamma version uses the exact fact that a sum of independent gamma variables is also gamma.
4. **Computed risk measures:** expected loss, Value at Risk (VaR) and Tail Value at Risk (TVaR).
5. **Checked the simulation** with a convergence plot and by repeating it across 10 random seeds.
6. **Tested diversification** (the Central Limit Theorem effect) by varying the portfolio size, and ran scenarios for different smoker shares.

## Key Findings

**1. Claims are heavily right-skewed, and smokers drive the tail.**
The median claim is USD 9,382 against a mean of USD 13,270, with a maximum above USD 63,000. Smokers average USD 32,050 per year, compared with USD 8,434 for non-smokers.

**2. A 1,000-person portfolio needs about USD 0.90M of capital above expected losses.**
Expected annual loss is USD 13.27M (USD 13,272 per person). It rises to USD 13.91M at VaR 95% and USD 14.18M at VaR 99%, so surviving a 1-in-100 year requires about USD 0.90M (USD 903,452) of extra capital.

![Loss distribution](outputs/loss_distribution.png)

**3. The simulation is accurate, and the two methods agree.**
VaR 99% varies by only about USD 0.01M across random seeds. The empirical bootstrap (mean USD 13.272M, VaR 99% USD 14.175M) closely matches the fitted gamma model (mean USD 13.273M, VaR 99% USD 14.187M), within about 0.1%.

**4. Diversification shrinks risk per dollar, while a rising smoker share raises cost.**
The ratio of VaR 99% to expected loss falls from 1.33 at 50 policies to 1.07 at 1,000 and 1.03 at 5,000. Raising the smoker share from 10% to 40% increases expected losses from USD 10.80M to USD 17.88M, and the premium needed (for a 5% shortfall risk) from USD 11,422 to USD 18,582 per person.

![Diversification](outputs/diversification.png)

## Recommendations
1. **Set the baseline premium at USD 13,914 per person** (about USD 642 above the USD 13,272 expected cost), which keeps the chance of a shortfall to 5%, or 1 year in 20. This covers claims only, before expenses and profit.
2. **Hold at least USD 0.90M in capital reserves** to survive a 1-in-100 year.
3. **Monitor and price for smoker share.** Each 10-point rise in the share of smokers adds roughly USD 2.3M-2.4M to expected annual losses, so track the mix and use smoker-adjusted pricing.

## Limitations
- **One annual total per person.** The data combines all yearly bills into a single number, so claim frequency cannot be separated from severity, and deductibles and policy caps cannot be modeled.
- **Independent policyholders.** The simulation ignores shocks that affect many people at once, such as severe flu seasons, pandemics or medical inflation.
- **Small, static sample.** Results rely on a one-time public dataset of 1,338 people, so enrollment shifts and rising healthcare costs are not captured, and tail estimates are uncertain.

## Repo Structure
```
risk_simulation.ipynb   full analysis with outputs
outputs/                charts
requirements.txt        Python libraries
```

## How to Reproduce
1. Download "insurance.csv" from Kaggle (Medical Cost Personal Dataset) into a `data/` folder.
2. `py -m pip install -r requirements.txt`
3. `py -m notebook` and open `risk_simulation.ipynb`.
4. Run all cells.
