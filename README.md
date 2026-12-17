# Rainy Days and Citi Bike Departures in Manhattan

A Bayesian causal analysis of how rain affects Citi Bike use near Central Park.

Final project for Foundations of Data Science (NYU Tandon, Fall 2026) by Vansh Mehta, Ahana Shaikh and Aayush Savla.

## The question

How much does a rainy day change the number of daily Citi Bike departures at stations near Central Park, compared with a dry day in the same month?

## The result

After adjusting for calendar month, a rainy day has **0.78 times** the departures of a dry day in the same month. That is a **22% decrease**, with a 94% credible interval of 0.73 to 0.83.

![Posterior of the rate ratio](figures/rate_ratio_posterior.png)

## Data

Two public sources, for May 1 to September 30, 2024 (153 days):

- **Citi Bike trip histories**: daily departures at the 20 stations nearest the NOAA Central Park weather station. The stations were chosen using April 2024 only, before the study period.
- **NOAA GHCN-Daily** (station USW00094728, Central Park): daily precipitation. A day counts as rainy if precipitation was at least 1 mm. There were 46 rainy days.

`data/analysis_table.csv` is the final table, one row per day:

| Column | Meaning |
|---|---|
| `date` | Calendar date |
| `departures` | Trips that started at the 20 stations that day |
| `prcp_mm` | Precipitation in mm |
| `rain` | 1 if `prcp_mm` is at least 1, otherwise 0 |
| `month_idx` | 0 = May through 4 = September |
| `month` | Month name |

## Method

**Causal model.** Month affects both how often it rains and how many people ride, so it is a confound. Adjusting for Month closes the backdoor path Rain ← Month → Departures.

![DAG](figures/dag.png)

**Statistical model.** A Negative Binomial regression with a log link and index-encoded predictors, fitted with PyMC:

```
Departures ~ NegativeBinomial(mu, kappa)
log(mu) = alpha[Rain] + gamma[Month]      (May is the reference month)
rate ratio = exp(alpha[rainy] - alpha[dry])
```

An unadjusted model without the month term is fitted for comparison.

**Checks.**

- Priors chosen with prior predictive simulation, using the April 2024 level as outside information.
- Validation on simulated data with known parameters. The adjusted model recovered a true rate ratio of 0.65 as 0.62 (0.56 to 0.67). The unadjusted model gave 0.72.
- MCMC diagnostics on the real data: 0 divergences, R-hat at most 1.002, bulk effective sample size above 1,000.
- Posterior predictive check: the 94% predictive interval covers 93% of the observed days.

![Posterior predictive check](figures/posterior_predictive_check.png)

## Findings

| Model | Rate ratio | 94% interval |
|---|---|---|
| Adjusted for Month | 0.78 | 0.73 to 0.83 |
| Unadjusted | 0.77 | 0.72 to 0.83 |

- Rain reduces daily departures by about 22%. More than 99.9% of the posterior is below 1.
- Month was a weak confound in 2024: the month effects were small, and rainy days were spread fairly evenly across the months.
- In the simulation, where Month was made a strong confound, leaving it out biased the estimate.
- The model under-predicts the spread of rainy days. A few rainy days had very low ridership, and they were not the wettest days, which suggests that the timing of rain matters.

![Adjusted vs unadjusted](figures/adjusted_vs_unadjusted.png)

## Repository

```
citibike_rain_analysis.ipynb    The full analysis, with outputs
report/final_report.pdf         The 20-page write-up
data/analysis_table.csv         The 153-day analysis table
figures/                        Key figures
requirements.txt                Python packages
```

## Running the notebook

The easiest way is Google Colab: upload `citibike_rain_analysis.ipynb` and choose **Runtime > Run all**.

To run it locally:

```
pip install -r requirements.txt
jupyter notebook citibike_rain_analysis.ipynb
```

The notebook downloads the Citi Bike trip files for April to September 2024 and the NOAA precipitation data on the first run. This takes 20 to 40 minutes and several gigabytes of disk space. Later runs reuse the downloaded files.

## Limitations

The model has three variables. Temperature, day of week and holidays are not included and could still confound the result. Rain is a yes-or-no measure from one weather station, and the analysis covers one summer at 20 stations.

## References

- Bean, R., Pojani, D., & Corcoran, J. (2021). How does weather affect bikeshare use? A comparative analysis of forty cities across climate zones. *Journal of Transport Geography, 95*, 103155.
- Citi Bike System Data. https://citibikenyc.com/system-data
- Menne, M. J., et al. (2012). An overview of the Global Historical Climatology Network-Daily database. *Journal of Atmospheric and Oceanic Technology, 29*, 897-910.
